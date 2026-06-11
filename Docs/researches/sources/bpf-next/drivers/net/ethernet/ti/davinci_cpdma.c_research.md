# Research: sources/bpf-next/drivers/net/ethernet/ti/davinci_cpdma.c

Source group: `group-002667-a5862975ae1d`
Grouped report: `Docs/researches/groups/group-002667-a5862975ae1d_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/davinci_cpdma.c`
- Purpose: TI CPDMA controller/channel/descriptor implementation for EMAC-class devices.
- Important symbols: `struct cpdma_ctlr`, `struct cpdma_chan`, `struct cpdma_desc_pool`; controller lifecycle is `cpdma_ctlr_create/start/stop/destroy`; data path is `cpdma_chan_submit*()` and `cpdma_chan_process()`.
- Configuration/state: descriptor pool can use on-chip RAM or coherent DDR; `has_ext_regs` enables shaper/control register access; TX/RX descriptor counts are split across channels and can be reweighted via `cpdma_chan_set_weight()`.
- Dependencies: DMA mapping API, `gen_pool`, MMIO register macros, and public definitions from `davinci_cpdma.h`.
- Integration role: generic DMA engine used by TI EMAC drivers. The MAC owns callbacks (`cpdma_handler_fn`) and channel setup while this file manages descriptors, teardown, and interrupt state.
- Risks: teardown and reset paths rely on polling loops with `udelay()`; rate limiting requires channels to be configured in contiguous order from the lowest TX channel; descriptor pool free API ignores `num_desc` and effectively frees one descriptor at a time, which matches current use but is easy to misuse.
- Study notes: the core invariant is “channel queue head/tail mirrors hardware descriptor chain”; EOQ recovery in `__cpdma_chan_submit()` is the key recovery path after hardware stops at end-of-queue.
