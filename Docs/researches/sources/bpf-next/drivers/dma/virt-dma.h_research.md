# Research: sources/bpf-next/drivers/dma/virt-dma.h

Source group: `group-001275-afb38b3ceb91`
Grouped report: `Docs/researches/groups/group-001275-afb38b3ceb91_research.md`

## `sources/bpf-next/drivers/dma/virt-dma.h`
Inline API and data structures for `virt-dma`, defining the virtual descriptor/channel state machine used by several DMA drivers.

- Purpose: exposes `struct virt_dma_desc` and `struct virt_dma_chan` plus inline helpers for prepare, issue, complete, terminate, synchronize, and resource teardown.
- Important symbols/configuration: descriptor lists `desc_allocated`, `desc_submitted`, `desc_issued`, `desc_completed`, `desc_terminated`; helpers `vchan_tx_prep()`, `vchan_issue_pending()`, `vchan_cookie_complete()`, `vchan_vdesc_fini()`, `vchan_terminate_vdesc()`, `vchan_get_all_descriptors()`, `vchan_synchronize()`.
- Integration role: drivers allocate a container struct embedding `virt_dma_desc`, call `vchan_tx_prep()` in their prep routines, move work into hardware when `vchan_issue_pending()` reports issued descriptors, and call `vchan_cookie_complete()` or `vchan_cyclic_callback()` from IRQ/tasklet context.
- Reuse semantics: `vchan_vdesc_fini()` either returns a descriptor to `desc_allocated` if `DMA_CTRL_REUSE` is set or calls the driver’s `desc_free()` callback.
- Risks: most helpers require `vc->lock` to be held; misuse can corrupt list state or race callbacks; `vchan_get_all_descriptors()` also drains completed/terminated lists, so callers must understand teardown side effects.
- Study notes: this header contains most of the virtual-channel contract. The `.c` file mostly implements non-inline submission/callback plumbing around these rules.
