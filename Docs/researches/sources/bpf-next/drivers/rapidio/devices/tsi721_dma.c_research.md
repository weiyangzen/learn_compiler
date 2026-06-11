# Research: sources/bpf-next/drivers/rapidio/devices/tsi721_dma.c

Source group: `group-003118-c44f191772e2`
Grouped report: `Docs/researches/groups/group-003118-c44f191772e2_research.md`

## `sources/bpf-next/drivers/rapidio/devices/tsi721_dma.c`
- Purpose: DMAengine adapter for Tsi721 block DMA channels, enabling RapidIO data transfers through the generic Linux DMAengine API.
- Important symbols: per-channel state `tsi721_bdma_chan`, per-transfer state `tsi721_tx_desc`, channel init/free routines, `tsi721_prep_rio_sg()`, `tsi721_tx_submit()`, tasklet-based completion/error handler `tsi721_dma_tasklet()`, and registration helpers `tsi721_register_dma()` / `tsi721_unregister_dma()`.
- Dependencies/integration: plugs into `mport->dma`, uses the Tsi721 register/descriptor definitions from `tsi721.h`, and is consumed both by kernel DMAengine clients and by `rio_mport_cdev` when `CONFIG_RAPIDIO_DMA_ENGINE` is enabled.
- Risks/study notes: descriptor-ring bookkeeping is subtle (`wr_count`, `wr_count_next`, `sts_rdptr`, link descriptor wrap); transfer assembly merges contiguous SG entries, error recovery reinitializes channels on abort, and shutdown paths must synchronize IRQs/tasklets before freeing DMA memory.
