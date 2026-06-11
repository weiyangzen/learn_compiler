# Research: sources/bpf-next/drivers/dma/fsldma.c

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/fsldma.c`
Freescale Elo-series DMAEngine driver for OF/platform-described MPC83xx/MPC85xx controllers. Core flow is descriptor-pool allocation (`fsl_dma_alloc_descriptor()`), software queueing across `ld_pending`/`ld_running`/`ld_completed`, hardware programming via `set_cdar()`/`set_mr()`/`dma_start()`, and interrupt+tasklet cleanup through `fsldma_chan_irq()` and `dma_do_tasklet()`. Important integration points are DMAEngine ops registration in `fsldma_of_probe()`, OF child-channel discovery in `fsl_dma_chan_probe()`, PM save/restore of `MR`, and exported `fsl_dma_external_start()` for external-trigger mode. Main risks are subtle list/cookie lifecycle bugs, mixed 83xx/85xx feature handling, timeout-based halts/resets, and the fact that descriptor completion is inferred from current CDAR/idle state rather than an explicit per-descriptor completion register.
