# Research: sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_dma.h

Source group: `group-000783-9906947efe4a`
Grouped report: `Docs/researches/groups/group-000783-9906947efe4a_research.md`

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_dma.h`
- Purpose: register fields and descriptor layouts for Ethernet/serial DMA engines plus the generic data mover.
- Important symbols: DMA config fields (`M_DMA_*`, `S_DMA_*`), descriptor formats `DSCRA/DSCRB`, Ethernet RX/TX status bits, serial status bits, data-mover descriptor base/current-address fields, and pass-gated CRC/checksum extensions.
- Dependencies: built on `sb1250_defs.h`; many definitions are enabled only for `1250 PASS3`, `112x PASS1`, or any `1480`.
- Integration role: consumed with `sb1250_regs.h`/MAC/SER register maps to build rings, interpret descriptors, and program checksum/CRC offload.
- Risks/study notes: descriptor semantics vary materially by chip/pass, especially unaligned-ring support and option bits; callers must also heed comments that some address fields are masked raw addresses, not pre-shifted values.
