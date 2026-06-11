# Research: sources/bpf-next/tools/testing/selftests/sync/Makefile

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/sync/Makefile`
Purpose: custom build for the sync selftest executable `sync_test` from shared objects plus separately compiled test case objects. Important configuration: pthread-enabled `CFLAGS`/`LDFLAGS`, custom `TEST_CUSTOM_PROGS`, explicit `OBJS` and `TESTS`, and different compile rules for common objects vs test case objects. Dependencies/integration: assumes `lib.mk` will run/install `sync_test` as a custom program. Risks/study notes: object-only test files suggest a static registration model inside `sync_test`; build order and link composition matter.
