# Research: sources/bpf-next/lib/stmp_device.c

Source group: `group-003982-01f7dcbc0e72`
Grouped report: `Docs/researches/groups/group-003982-01f7dcbc0e72_research.md`

## `sources/bpf-next/lib/stmp_device.c`
- Purpose: reset helper for STMP hardware blocks by manipulating soft-reset and clock-gate bits in a register block.
- Important symbols: `stmp_clear_poll_bit()` and exported `stmp_reset_block()`, with `STMP_MODULE_CLKGATE` and `STMP_MODULE_SFTRST`.
- Dependencies/config: MMIO accessors (`readl`/`writel`), `udelay`, and register layout macros from `linux/stmp_device.h` such as `STMP_OFFSET_REG_CLR/SET`.
- Integration role: small SoC-specific utility reused by drivers for Freescale/STMP-style peripheral reset sequencing.
- Risks: timeout-based polling is fixed and small; hardware timing quirks could surface here. The sequence order matters: clear reset, clear gate, assert reset, wait for gate, then deassert/reset cleanup.
- Study notes: treat this as encoded hardware protocol, not generic reset logic. Any reordering would likely break silicon expectations.
