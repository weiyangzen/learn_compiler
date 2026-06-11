# Research: sources/bpf-next/include/linux/kcsan-checks.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kcsan-checks.h`
- Purpose: explicit KCSAN race-checking API plus assertions, scoped-access tracking, and optional barrier instrumentation.
- Important symbols:
  - low-level runtime hooks: `__kcsan_check_access()`, `__kcsan_mb/wmb/rmb/release()`.
  - access-type flags: `KCSAN_ACCESS_*`.
  - control helpers: `kcsan_disable_current()`, atomic region helpers, `kcsan_set_access_mask()`.
  - assertions: `ASSERT_EXCLUSIVE_WRITER`, `ASSERT_EXCLUSIVE_ACCESS`, `ASSERT_EXCLUSIVE_BITS`, scoped variants.
- Dependencies: compiler instrumentation macros, optional weak-memory/barrier instrumentation, list infrastructure via scoped access structs.
- Integration role: lets code annotate concurrency properties beyond what plain data-race detection can infer.
- Risks:
  - behavior depends on both config and whether the current translation unit is built with thread sanitizer instrumentation.
  - assertion macros can suppress/reshape checking expectations; misuse may hide real races.
- Study notes: scoped assertions are stronger because they keep the watched range registered for the whole lexical scope via cleanup attributes.
