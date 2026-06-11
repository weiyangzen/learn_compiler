# Research: sources/bpf-next/arch/sh/include/asm/irqflags.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/irqflags.h`
- Purpose/key symbols: Defines SH architectural disabled/enabled interrupt mask values for generic irqflags support.
- Dependencies/integration/risks: Only feeds `asm-generic/irqflags.h`. Study note: actual SR manipulation lives in assembly helpers elsewhere.
