# Research: sources/bpf-next/arch/arm/mach-omap2/dma.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/dma.c`
- Purpose: SoC integration metadata for the OMAP system DMA engine.
- Important symbols: `reg_map[]` defines global/channel register layout; `configure_dma_errata()` derives platform errata flags; `dma_attr` and `dma_plat_info` expose capabilities/stride/map info; `omap2_system_dma_init()` finalizes per-SoC setup.
- Dependencies: SoC/revision detection, `linux/omap-dma.h` types/macros, DT slave-map support.
- Integration role: supplies register ABI, capabilities, errata workarounds, and legacy slave maps to the generic OMAP DMA driver/platform layer.
- Risks: errata detection is highly silicon-specific and includes a likely suspicious comparison `omap_type() == OMAP2430_REV_ES1_0`; static capability bits vary by family and security type.
- Study notes: secure OMAP3 devices reserve HS channels and work around ROM IRQ residue.
