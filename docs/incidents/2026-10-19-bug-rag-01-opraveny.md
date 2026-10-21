# Incident: the weekly run went red because a bug was fixed

**Date:** 19. 10. 2026 · **Found by:** the weekly CI run (schedule, run `39238064612`) · **Cause:** a known bug on the target was fixed, the test was still marked as "expected to fail"

## Symptom

The Monday run failed with `4 failed, 311 passed`. All 4 failures were the same test, `BUG-RAG-01`, once per browser. The message was `Expected to fail, but passed.` The run one week earlier (12. 10.) was green.

## Investigation

1. Read the failed log: `gh run view 39238064612 --log-failed`. No test of the shop, the API or the RAG data failed. Only `BUG-RAG-01`, and only because it **passed**.
2. Was it a short outage or a flaky network? No. A flaky test fails sometimes. This test passed in every browser, also on the retry. A retry would not change anything.
3. Check the target: `curl -o /dev/null -w "%{http_code}" https://lukas-rag.vercel.app/_vercel/insights/script.js` gives `200`. On 9. 10. it gave `404`.
4. Check the code of the RAG demo: `git log -S insights` shows one commit only (7. 10., the script tag was added). The HTML did not change. The Analytics feature was switched on in the Vercel project settings between 12. and 19. 10.
5. Conclusion: not a regression and not flakiness. The bug was fixed, and the suite reported it. This is the behaviour [ADR-001](../decisions/ADR-001-bug-jako-test.md) was written for.

## Fix

- `BUG-RAG-01` is now the normal test `TC-RAG-56` (no `test.fail()`). It guards the fix: if the script fails again, the run goes red as a regression.
- [BUG-REPORTS.md](../../reports/BUG-REPORTS.md) keeps the report and marks it as fixed, with the dates.
- No retry policy was added. The suite already has one retry per test for short outages ([playwright.config.ts](../../playwright.config.ts)). More retries would hide real failures and would not have helped here.

## What I would do differently

- When I change a target I own, run its tests on the same day. I would have seen the unexpected pass a week earlier.

## Why it is written down

A red run is not always a broken product. Here it meant "good news, move the test". The log message said so in plain words. Reading it took one minute, guessing "flaky" and adding retries would have hidden it.
