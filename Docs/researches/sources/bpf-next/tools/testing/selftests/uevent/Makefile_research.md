# Research: sources/bpf-next/tools/testing/selftests/uevent/Makefile

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/uevent/Makefile`
Purpose: builds the single `uevent_filtering` kselftest binary. Important configuration: includes `../lib.mk`, sets `BINARIES := uevent_filtering`, appends `-Wl,-no-as-needed -Wall`, and defines `TEST_PROGS`/`EXTRA_CLEAN`. Integration role: standard kselftest make fragment that registers the test with the harness. Risks/study notes: no special libraries beyond libc are declared, so portability depends on headers and symbols already available in the selftest environment.
