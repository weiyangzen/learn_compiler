# Research: sources/bpf-next/arch/mips/include/asm/dec/kn02ba.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/dec/kn02ba.h`
- Purpose: `KN02-BA` / DECstation 5000/1xx machine-specific deltas on top of common `kn02xa`.
- Important symbols/config: CPU interrupt assignments, I/O ASIC interrupt meanings, MER/MSR reserved-bit annotations, and additional SSR bits like `KN02BA_IO_SSR_TXDIS*`.
- Dependencies/integration/risk: explicitly includes `kn02xa.h` for shared definitions. Integration is board-specialized decode of common ASIC registers; risks are status bits marked `(*)` that are not actual IRQ sources.
