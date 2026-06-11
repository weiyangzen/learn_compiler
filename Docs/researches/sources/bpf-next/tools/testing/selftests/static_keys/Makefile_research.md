# Research: sources/bpf-next/tools/testing/selftests/static_keys/Makefile

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/static_keys/Makefile`
Purpose: declares the static keys shell selftest without building binaries. Important configuration: empty `all:` target to avoid running tests on plain `make`, `TEST_PROGS := test_static_keys.sh`. Dependencies/integration: standard `lib.mk` inclusion. Risks/study notes: build-time inert by design.
