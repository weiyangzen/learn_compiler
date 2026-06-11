# Research: sources/bpf-next/tools/testing/selftests/ptp/Makefile

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/ptp/Makefile`
- Purpose: build manifest for PTP selftests.
- Important symbols/configuration: compiles generated program `testptp`, installs shell test `phc.sh`, adds `$(KHDR_INCLUDES)` and links `-lrt`.
- Dependencies/integration: standard `lib.mk` selftests integration.
- Risks/study notes: `phc.sh` is runtime-device dependent, while `testptp` is a generic utility/test binary.
