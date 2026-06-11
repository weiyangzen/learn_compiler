# Research: sources/bpf-next/drivers/dma/fsl-edma-main.c

Source group: `group-001262-112a1d02e287`
Grouped report: `Docs/researches/groups/group-001262-112a1d02e287_research.md`

## `sources/bpf-next/drivers/dma/fsl-edma-main.c`
- Purpose: platform-driver front end for Freescale/NXP eDMA variants; handles SoC match data, IRQ topology, DT channel translation, PM-domain hookup, probe/remove, and DMA device registration.
- Important symbols: `fsl_edma_probe()`, `fsl_edma_xlate()`, `fsl_edma3_xlate()`, multiple IRQ init paths (`fsl_edma_irq_init`, `fsl_edma2_irq_init`, `fsl_edma3_irq_init`, `fsl_edma3_or_irq_init`), and per-SoC `struct fsl_edma_drvdata` instances.
- Dependencies/integration: plugs common routines from `fsl-edma-common.c` into dmaengine ops; selects xlate function based on whether DMAMUX resources exist; handles suspend-late/resume-early because clients depend on the engine.
- Risks/study notes: this file is heavily flag-driven; understanding a given SoC requires pairing its compatible string with the chosen `drvdata`. `fsl_edma_probe()` calls `dmaenginem_async_device_register()`, which appears inconsistent with the usual dmaengine API naming and is worth verifying. DT argument interpretation differs between classic DMAMUX and eDMA3+ paths.
