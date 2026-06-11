# Research: sources/bpf-next/tools/testing/selftests/nolibc/nolibc-test-linkage.c

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/nolibc/nolibc-test-linkage.c`
- Purpose: linkage/construction helper for nolibc tests, exposing an `errno` address accessor and constructor side effects.
- Important symbols/config: `linkage_test_errno_addr()`, global `linkage_test_constructor_test_value`, two `__attribute__((constructor))` functions setting bit flags.
- Dependencies/integration: consumed with the companion header by broader nolibc linkage tests.
- Risks/study notes: constructors only prove execution happened via bit accumulation; they do not assert a strict constructor order.
