# Research: sources/bpf-next/tools/testing/selftests/watchdog/Makefile

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/watchdog/Makefile`
- Purpose: minimal kselftest build file for the watchdog userspace test.
- Important symbols/config: `TEST_GEN_PROGS := watchdog-test` tells `../lib.mk` to build and install the generated binary.
- Dependencies: kselftest common rules from `../lib.mk`.
- Integration role: plugs a single C test into the selftests harness with no custom flags or extra sources.
- Risks/study notes: no per-target config here, so any platform-specific needs must live in `watchdog-test.c` or shared kselftest rules.
