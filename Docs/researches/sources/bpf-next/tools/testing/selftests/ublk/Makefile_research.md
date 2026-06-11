# Research: sources/bpf-next/tools/testing/selftests/ublk/Makefile

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/Makefile`
Purpose: builds the `kublk` userspace server plus `metadata_size`, registers a large shell test suite, and provides convenience targets for grouped or parallel test execution. Important configuration: `LDLIBS += -lpthread -lm -luring`, `TEST_GEN_PROGS_EXTENDED = kublk metadata_size`, `STANDALONE_UTILS := metadata_size.c`, and dynamic `run_<group>` generation from `TEST_PROGS`. Integration role: central build/orchestration file for the ublk selftest subsystem. Risks/study notes: grouped parallel runs use `xargs -P ... || true`, so target exit behavior is intentionally loose outside normal kselftest TAP mode.
