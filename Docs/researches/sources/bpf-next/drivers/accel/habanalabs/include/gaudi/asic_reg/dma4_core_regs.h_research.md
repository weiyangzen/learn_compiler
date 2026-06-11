# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma4_core_regs.h

Source group: `group-000988-9797cf90a62a`
Grouped report: `Docs/researches/groups/group-000988-9797cf90a62a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma4_core_regs.h`
- Purpose: auto-generated register offset header for `DMA4_CORE` at base `0x580000`.
- Important symbols/configuration: same core-DMA set: engine config, src/dst base addresses, tensor extents and strides, `COMMIT`, completion writeback, transaction protection/security attributes, read/write outstanding-depth and cache/user controls, rate limiting, error reporting, status, and debug memory/counters.
- Dependencies: pure macro header; consumers need separate code for bitfield composition and MMIO.
- Integration role: maps the DMA4 execution engine’s control/status interface into compile-time constants for the Gaudi driver.
- Risks: ABI fragility is the main concern; any stale generator output or accidental mix with another core header would misprogram hardware without help from the type system.
- Study notes: this header is structurally interchangeable with the other `DMA*_CORE` files; track it mainly by base address and engine number.
