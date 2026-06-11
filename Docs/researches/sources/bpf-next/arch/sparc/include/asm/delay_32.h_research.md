# Research: sources/bpf-next/arch/sparc/include/asm/delay_32.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/delay_32.h`
Purpose: SPARC32 busy-wait delay routines. Important symbols: inline `__delay()`, out-of-line `__udelay/__ndelay`, `udelay`, `ndelay`, SMP-aware `__udelay_val`. Dependencies: `cpudata.h` or `loops_per_jiffy`. Integration role: timing primitive for drivers and low-level code. Risks/study notes: `udelay` calibration source differs between SMP and UP; accuracy depends on per-CPU `udelay_val`.
