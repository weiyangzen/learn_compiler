# Research: sources/bpf-next/arch/mips/include/asm/sgi/mc.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/sgi/mc.h`
- Purpose: register definitions for the SGI memory controller, including refresh, parity/error control, GIO config, bank config, DMA/TLB programming, and bus locks.
- Key symbols: `struct sgimc_regs`, numerous `SGIMC_*` bitfields for control/status/config, bank base/size constants, global `sgimc`, and `sgimc_init()`.
- Dependencies/integration/risk: central to SGI IP2x memory, DMA, and error handling. Risk is high because many registers affect reset/endianness/parity behavior and DMA address translation; misuse can destabilize the whole platform.
