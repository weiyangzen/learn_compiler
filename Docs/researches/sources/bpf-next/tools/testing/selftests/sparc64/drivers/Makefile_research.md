# Research: sources/bpf-next/tools/testing/selftests/sparc64/drivers/Makefile

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/sparc64/drivers/Makefile`
Purpose: builds the `adi-test` binary and exposes `drivers_test.sh` as the subdir test program. Important configuration: local include path `-I.`, explicit rule for `adi-test.c`, and inclusion of `../../lib.mk`. Dependencies/integration: consumed by the parent sparc64 Makefile’s recursive build/install logic. Risks/study notes: straightforward, but test usefulness depends entirely on `/dev/adi` support and module availability.
