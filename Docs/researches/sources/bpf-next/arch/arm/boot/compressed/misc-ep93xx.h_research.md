# Research: sources/bpf-next/arch/arm/boot/compressed/misc-ep93xx.h

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/misc-ep93xx.h`
- Purpose: EP93xx decompressor-time hardware workarounds, mainly disabling TS72xx watchdogs and resetting Ethernet MAC DMA before decompression.
- Important symbols/config: `ep93xx_ethernet_reset()`, `ts72xx_watchdog_disable()`, `ep93xx_decomp_setup()`, raw MMIO helpers, and board predicates like `machine_is_ts72xx()`.
- Dependencies/integration: included by `misc.c` only when `CONFIG_ARCH_EP93XX=y`.
- Risks/study notes: direct fixed-address MMIO and board filtering make this a fragile but practical firmware-cleanup shim; duplicate machine checks are visible (`edb9302a`, `edb9307a`, `edb9315a` each repeated).
