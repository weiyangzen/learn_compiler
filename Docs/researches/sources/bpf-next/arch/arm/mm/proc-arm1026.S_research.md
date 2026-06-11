# Research: sources/bpf-next/arch/arm/mm/proc-arm1026.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-arm1026.S`
- Purpose: ARM1026EJ-S backend with v5TEJ capabilities and suspend-related differences from earlier ARM10xx cores.
- Key symbols/config: `cpu_arm1026_*`, `arm1026_*`, `__arm1026_setup`, `arm1026_crval`, `__arm1026_proc_info`; uses `v5t_early_abort` and advertises `HWCAP_JAVA`.
- Dependencies/integration: Shares cache/DMA/MMU patterns with neighboring ARM10xx files but uses test/clean/invalidate-all instructions in some whole-cache paths.
- Risks/study notes: `__arm1026_setup` optionally disables writeback explicitly under `CONFIG_CPU_DCACHE_WRITETHROUGH`; that materially changes DMA coherency assumptions.
