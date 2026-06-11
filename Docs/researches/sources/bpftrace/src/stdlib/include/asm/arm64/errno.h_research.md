# Research: sources/bpftrace/src/stdlib/include/asm/arm64/errno.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/arm64/errno.h`
Purpose: arm64-local errno header; numerically it mirrors generic Linux errno definitions. Important symbols: `E*` macro table layered on `asm-generic/errno-base.h`. Dependencies: generic base errno header. Integration: provides the arch include path expected by some sources. Risks/study notes: arch-local duplication still carries sync risk even when values match generic today.
