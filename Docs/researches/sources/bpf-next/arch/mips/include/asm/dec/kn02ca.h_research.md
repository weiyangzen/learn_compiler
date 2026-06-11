# Research: sources/bpf-next/arch/mips/include/asm/dec/kn02ca.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/dec/kn02ca.h`
- Purpose: `KN02-CA` / Maxine-specific definitions, layered over `kn02xa`.
- Important symbols/config: CPU/I/O ASIC interrupt assignments, Maxine memory register bits (`KN02CA_MER_INTR`, `KN02CA_MSR_*`), and SSR bits for ISDN/floppy/video/ACCESS.bus reset and power LED.
- Dependencies/integration/risk: includes `kn02xa.h`; several symbol names use `KN03CA_IO_SSR_*`, which is historically odd but visible here. Same status-vs-IRQ ambiguity exists for starred bits.
