# Research: sources/bpf-next/samples/damon/Makefile

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/damon/Makefile`
- Purpose: kbuild entries for DAMON samples.
- Key config: conditionally builds `wsse.o`, `prcl.o`, and `mtier.o` from the Kconfig symbols.
- Integration: thin bridge between sample Kconfig options and module objects.
