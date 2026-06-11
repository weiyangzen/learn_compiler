# Research: sources/bpf-next/arch/arm/mach-omap2/io.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/io.c`
- Purpose: core mach-omap2 bring-up: static IO mappings, early SoC init sequences, SDRC reprogramming, hwmod postsetup, and clock init orchestration.
- Important symbols: per-family `map_desc` arrays and `*_map_io()` functions; `omap*_init_early()`/`*_init_late()`; `_omap2_init_reprogram_sdrc()`; `omap_sdrc_init()`; `omap_clk_init()`.
- Dependencies: broad cross-subsystem reach: clocks, PRCM, hwmods, SDRC, secure init, powerdomains/clockdomains, TAP/control base init, DT clock setup.
- Integration role: this is the central early-boot coordinator that establishes virtual mappings, detects silicon, initializes domain databases, and wires later PM/clock hooks.
- Risks: ordering is critical and very SoC-specific; early functions assume fixed physical addresses and mixed DT/legacy initialization; `omap_clk_soc_init` must be set correctly by family init before `omap_clk_init()`.
- Study notes: `omap2_control_base_init()` happens before revision/feature detection because `id.c` depends on control-module reads.
