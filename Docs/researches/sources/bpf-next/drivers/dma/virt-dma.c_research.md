# Research: sources/bpf-next/drivers/dma/virt-dma.c

Source group: `group-001275-afb38b3ceb91`
Grouped report: `Docs/researches/groups/group-001275-afb38b3ceb91_research.md`

## `sources/bpf-next/drivers/dma/virt-dma.c`
Core reusable implementation for virtual DMA channels/descriptors used by multiple DMAengine drivers in this subset.

- Purpose: provides queueing, submission, callback scheduling, descriptor reuse, and cleanup primitives for drivers that manage hardware separately but want standard DMAengine bookkeeping.
- Important symbols/configuration: `vchan_tx_submit()`, `vchan_tx_desc_free()`, `vchan_find_desc()`, `vchan_dma_desc_free_list()`, `vchan_init()`; tasklet callback `vchan_complete()`.
- Execution model: submission assigns a cookie then moves descriptors from `desc_allocated` to `desc_submitted`; drivers later splice `desc_submitted` into `desc_issued`, and completion moves descriptors into `desc_completed` for tasklet-driven callback/free.
- Callback behavior: `vchan_complete()` handles one pending cyclic callback via `vc->cyclic`, then drains the completed list, invokes per-descriptor callbacks, and finalizes each descriptor through `vchan_vdesc_fini()`.
- Dependencies/integration: tightly coupled with inline helpers in `virt-dma.h`; used by UniPhier and Xilinx XDMA drivers here.
- Risks: state is distributed across five internal lists plus an optional `cyclic` pointer, so drivers must respect locking and list transitions exactly; `vchan_find_desc()` only searches `desc_issued`, not submitted/allocated/completed lists.
- Study notes: this file is generic infrastructure, not hardware-specific logic; understanding its lifecycle explains how `virt-dma`-based drivers can stay small.
