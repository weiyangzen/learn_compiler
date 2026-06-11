# Research: sources/bpf-next/tools/testing/selftests/powerpc/dscr/Makefile

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/dscr/Makefile`
Purpose: build the DSCR selftest suite. Important configuration is linking pthread for the tests that use threads and pulling shared `../harness.c` and `../utils.c`. Integration is a conventional sub-suite build file.
