# Research: sources/bpf-next/drivers/misc/lkdtm/bugs.c

Source group: `group-002305-c381ad6b654a`
Grouped report: `Docs/researches/groups/group-002305-c381ad6b654a_research.md`

## `sources/bpf-next/drivers/misc/lkdtm/bugs.c`
- Purpose: LKDTM crash-test category covering logic bugs, stack corruption/exhaustion, lockups, bounds violations, list corruption, stack guard checks, SMEP/PAC tests, and related destructive validations.
- Important symbols:
  - Initialization: `lkdtm_bugs_init()`, recursion depth logic.
  - Crash/bug entry points: `lkdtm_PANIC`, `lkdtm_BUG`, `lkdtm_EXCEPTION`, `lkdtm_LOOP`, `lkdtm_EXHAUST_STACK`, etc.
  - Mitigation checks: `lkdtm_CORRUPT_STACK*`, `lkdtm_REPORT_STACK_CANARY`, `lkdtm_ARRAY_BOUNDS`, `lkdtm_FAM_BOUNDS`, `lkdtm_PTR_BOUNDS`, `lkdtm_CORRUPT_LIST_*`, `lkdtm_UNSET_SMEP`, `lkdtm_CORRUPT_PAC`.
  - Registration table: `crashtypes[]`, `bugs_crashtypes`.
- Dependencies/integration:
  - Uses many core kernel facilities: hrtimers, stop_machine, sched/CPU APIs, task stacks, UBSAN-related expectations, arch-specific behavior.
  - Consumed by LKDTM core via the exported `bugs_crashtypes` category.
- Risks:
  - Almost every function intentionally crashes, wedges, corrupts, or violates invariants; this code is for hardening verification only.
  - Expected behavior is heavily config- and arch-dependent; many tests emit `XFAIL`/expected-config diagnostics rather than universal pass/fail.
- Study notes:
  - Each `lkdtm_*` function is a standalone fault model.
  - The most interesting modern coverage here is around compiler/runtime-enforced bounds, canaries, guard pages, SMEP, and PAC.
