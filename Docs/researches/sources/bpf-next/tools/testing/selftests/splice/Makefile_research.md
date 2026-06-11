# Research: sources/bpf-next/tools/testing/selftests/splice/Makefile

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/splice/Makefile`
Purpose: builds splice selftests and shell drivers. Important configuration: shell tests in `TEST_PROGS`, binaries `default_file_splice_read` and `splice_read` in `TEST_GEN_PROGS_EXTENDED`. Dependencies/integration: uses `lib.mk` standard rules. Risks/study notes: split between compiled helpers and shell assertions.
