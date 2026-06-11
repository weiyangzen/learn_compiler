# Research: sources/bpftrace/src/stdlib/include/asm/loongarch/errno.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/loongarch/errno.h`
Purpose: LoongArch-local errno table; content matches the generic Linux numbering. Important symbols: extended `E*` defines on top of `asm-generic/errno-base.h`. Dependencies: generic errno base. Integration: supplies `<asm/errno.h>` for LoongArch without depending on host headers. Risks/study notes: numeric consistency matters more than code complexity here.
