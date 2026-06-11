# Research: sources/bpf-next/arch/arm/mach-omap2/sram.h

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/sram.h`
Purpose: public interface for SRAM-resident helpers and the SRAM manager. It declares the copied wrapper APIs (`omap2_sram_ddr_init`, `omap2_sram_reprogram_sdrc`, `omap2_set_prcm`), raw assembly entrypoints plus `_sz` symbols, restore/init hooks, PM-dependent `omap_push_sram_idle()`, and fixed SRAM physical bases. Integration role: ties C init code to assembly blobs and any callers needing SRAM-executed memory/clock reprogramming. Risks/study: ABI depends on assembly symbol signatures and exact size symbols remaining synchronized.
