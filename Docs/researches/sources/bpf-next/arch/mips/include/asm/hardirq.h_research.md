# Research: sources/bpf-next/arch/mips/include/asm/hardirq.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/hardirq.h`
- Purpose: arch hardirq wrapper exporting bad-IRQ acknowledgment and generic hardirq support.
- Important symbols/config: `ack_bad_irq` extern/redefine, includes `asm-generic/hardirq.h`.
- Dependencies/integration/risk: tiny integration shim.
