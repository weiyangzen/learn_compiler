# Research: sources/bpf-next/tools/testing/selftests/mount/Makefile

Source group: `group-004637-4ec490624ac9`
Grouped report: `Docs/researches/groups/group-004637-4ec490624ac9_research.md`

## `sources/bpf-next/tools/testing/selftests/mount/Makefile`
- Purpose: build/run manifest for basic mount selftests.
- Important symbols/config: `CFLAGS = -Wall -O2`; `TEST_PROGS := run_unprivileged_remount.sh run_nosymfollow.sh`; `TEST_GEN_FILES := unprivileged-remount-test nosymfollow-test`; includes `../lib.mk`.
- Dependencies/integration: compiles the two C binaries and exposes the wrapper scripts to the kselftest runner.
- Risks/study notes: simple makefile, but the split between `TEST_PROGS` and `TEST_GEN_FILES` matters because the scripts are the top-level test entry points.
