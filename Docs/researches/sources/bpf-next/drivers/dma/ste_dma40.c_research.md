# Research: sources/bpf-next/drivers/dma/ste_dma40.c

Source group: `group-001271-7937b63265cc`
Grouped report: `Docs/researches/groups/group-001271-7937b63265cc_research.md`

## `sources/bpf-next/drivers/dma/ste_dma40.c`
- Purpose: full DMAengine driver for the ST-Ericsson DMA40 controller, covering logical and physical channels, memcpy/slave/cyclic transfers, interrupt handling, DT probing, and runtime/system PM.
- Important symbols: `stedma40_platform_data`, `d40_desc`, `d40_chan`, `d40_phy_res`, `d40_base`, `d40_gen_dmac`; revision-specific tables `il_v4a`/`il_v4b`, `dma_init_reg_v4a`/`dma_init_reg_v4b`; LCLA/LCPA constants and memcpy defaults.
- Core flow: `stedma40_filter()` selects/configures a channel, `d40_alloc_chan_resources()` binds a physical resource, `d40_prep_sg()` builds LLIs, `d40_tx_submit()` queues work, `d40_issue_pending()` starts it, `d40_handle_interrupt()` + `dma_tc_handle()` + `dma_tasklet()` complete it, and `d40_free_dma()` tears it down.
- Dependencies: Linux DMAengine core, scatterlists, platform/OF APIs, AMBA PrimeCell ID probing, clk/regulator/pm_runtime, plus low-level helpers from `ste_dma40.h` and `ste_dma40_ll.h`.
- Integration role: exposes three DMA devices (`dma_slave`, `dma_memcpy`, `dma_both`), translates OF DMA specifiers in `d40_xlate()`, and adapts behavior to controller revision and platform data.
- Risks: concurrency is dense across channel locks, shared physical-resource locks, interrupt/tasklet context, and PM; LCLA allocation/sync depends on strict alignment and DMA cache maintenance; logical-channel start/stop includes hardware workarounds and partial reload logic; probe error handling is intricate, and `d40_probe()` collapses `d40_of_probe()` failure to `-ENOMEM`.
- Study notes: track the difference between logical LCPA/LCLA programming and physical register programming; `soft_lli` is a hardware-bug workaround that changes transfer progression semantics; the resource model is “many logical channels may share one physical channel”.
