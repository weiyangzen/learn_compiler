# Research: sources/bpf-next/arch/arm/mach-omap1/sram-init.c

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/sram-init.c`
Purpose: detects/maps on-chip SRAM, manages a simple top-down executable SRAM allocator, and copies selected routines there with `fncpy`. Important symbols: `omap_sram_push_address()`, `omap_sram_push()`, `omap_detect_and_map_sram()`, `_omap_sram_reprogram_clock`, `omap1_sram_init()`. Dependencies/integration: uses CPU detection for SRAM size, executable mappings via `__arm_ioremap_exec`, page permission flips, and the assembly routine from `sram.S`. Risks/study notes: SRAM size is heuristic and secure SRAM must not be probed; allocator assumes a preserved bootloader prefix and no freeing.
