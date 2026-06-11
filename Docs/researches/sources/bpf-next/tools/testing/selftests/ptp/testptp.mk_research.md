# Research: sources/bpf-next/tools/testing/selftests/ptp/testptp.mk

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/ptp/testptp.mk`
- Purpose: standalone makefile for building `testptp` outside the kselftest `lib.mk` flow.
- Important symbols/configuration: `CC=$(CROSS_COMPILE)gcc`, `INC=-I$(KBUILD_OUTPUT)/usr/include`, `LDLIBS=-lrt`, `PROGS=testptp`.
- Dependencies/integration: expects generated kernel UAPI headers in `$(KBUILD_OUTPUT)/usr/include`.
- Risks/study notes: older style than the selftests `Makefile`; useful as a direct build recipe reference.
