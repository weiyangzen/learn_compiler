# Research: sources/bpf-next/samples/kmemleak/Makefile

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/kmemleak/Makefile`
- Purpose: builds the kmemleak test module.
- Key config: `CONFIG_SAMPLE_KMEMLEAK` selects `kmemleak-test.o`.
- Integration: module intentionally leaks objects so kmemleak can report them.
