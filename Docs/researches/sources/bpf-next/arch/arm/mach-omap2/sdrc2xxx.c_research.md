# Research: sources/bpf-next/arch/arm/mach-omap2/sdrc2xxx.c

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/sdrc2xxx.c`
- Purpose: OMAP2 SDRC timing/DLL management during CORE clock changes.
- Important symbols: `mem_timings`, `curr_perf_level`, `omap2xxx_sdrc_reprogram()`, `omap2xxx_sdrc_init_params()`, `omap2xxx_sdrc_dll_is_unlocked()`.
- Dependencies/integration: tied to PRCM voltage-setup registers, SDRC state, and SRAM helper routines `omap2_sram_reprogram_sdrc()` / `omap2_sram_ddr_init()`.
- Risks/study notes: this is low-level clock/memory retiming code with IRQs disabled and SRAM trampolines. Behavior depends on DDR vs SDR mode and chip-select selection; comments note it intentionally violates normal C ABI expectations during SRAM calls.
