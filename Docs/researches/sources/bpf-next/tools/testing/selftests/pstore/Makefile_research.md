# Research: sources/bpf-next/tools/testing/selftests/pstore/Makefile

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/pstore/Makefile`
- Purpose: kselftest build/run manifest for pstore tests.
- Important symbols/configuration: `TEST_PROGS := pstore_tests pstore_post_reboot_tests`, `TEST_FILES := common_tests pstore_crash_test`, custom `run_crash` target invoking the crash script, and `EXTRA_CLEAN := logs/* *uuid`.
- Dependencies/integration: includes `../lib.mk`, so it plugs into the standard selftests harness.
- Risks/study notes: comments state a pstore backend must already be registered; build file itself does not enforce that prerequisite.
