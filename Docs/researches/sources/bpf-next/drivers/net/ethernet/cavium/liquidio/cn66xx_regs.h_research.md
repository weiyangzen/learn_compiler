# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn66xx_regs.h

Source group: `group-002423-1d8a899681d0`
Grouped report: `Docs/researches/groups/group-002423-1d8a899681d0_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn66xx_regs.h`
- Purpose: register and bitfield definitions for CN66xx/CN6xxx hardware blocks: PCIe config, SLI windows, IQ/OQ registers, DMA counters, interrupts, BAR1, DPI, CIU, MIO, and LMC.
- Important symbols: `CN6XXX_SLI_*` queue/interrupt macros, `CN6XXX_INTR_*` masks, BAR1 register mapping macros, and absolute addresses like `CN6XXX_CIU_SOFT_RST` and `CN6XXX_MIO_RST_BOOT`.
- Dependencies: foundational header for CN66xx and CN68xx backends.
- Integration role: hardware ABI layer for queue layout, interrupt semantics, PCIe tuning, and reset/timebase access.
- Risks: very large macro surface; many helpers depend on callers knowing whether an address is BAR-relative or absolute. Errors here would silently corrupt device programming. Endianness-sensitive masks (`CN6XXX_INPUT_CTL_MASK`) are compile-time conditional and worth checking on non-LE builds.
- Study notes: group the definitions by hardware block rather than reading linearly; queue and interrupt macros are the most operationally important.
