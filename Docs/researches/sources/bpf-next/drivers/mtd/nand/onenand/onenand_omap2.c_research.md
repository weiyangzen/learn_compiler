# Research: sources/bpf-next/drivers/mtd/nand/onenand/onenand_omap2.c

Source group: `group-002335-7cf115d4b8ac`
Grouped report: `Docs/researches/groups/group-002335-7cf115d4b8ac_research.md`

## `sources/bpf-next/drivers/mtd/nand/onenand/onenand_omap2.c`
- OMAP2/3 glue for the generic OneNAND core: sets up controller-specific wait logic, optional GPIO-backed interrupt completion, optional DMA BufferRAM transfers, timing optimization via GPMC, then delegates flash semantics to `onenand_scan()`.
- Important symbols/config: `struct omap2_onenand`, `omap2_onenand_wait()`, `omap2_onenand_{read,write}_bufferram()`, `omap2_onenand_set_cfg()`, DT compatible `"ti,omap2-onenand"`, and `gpmc_omap_onenand_set_timings()`. Probe wires `mtd.priv = &onenand`, may override `wait` and BufferRAM hooks, then registers the MTD device.
- Risks/study notes: DMA silently falls back to PIO on alignment/mapping/panic-write constraints; `omap2_onenand_get_freq()` returns `54` MHz but the latency switch handles `56`, which looks suspicious; write DMA maps with `dma_map_single()` but unmaps with `dma_unmap_page()`, so the DMA lifetime/API pairing deserves scrutiny.
