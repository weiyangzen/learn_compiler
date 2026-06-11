# Research: sources/bpf-next/drivers/media/platform/ti/vpe/vpdma.c

Source group: `group-002223-6165a0a38da3`
Grouped report: `Docs/researches/groups/group-002223-6165a0a38da3_research.md`

## `sources/bpf-next/drivers/media/platform/ti/vpe/vpdma.c`
- Purpose: reusable VPDMA helper library for TI media blocks; it defines data-format tables, descriptor-list allocation/submission, DMA buffer mapping, interrupt/list helpers, client register helpers, and asynchronous firmware loading.
- Important symbols/configuration: exported format tables `vpdma_yuv_fmts[]`, `vpdma_rgb_fmts[]`, `vpdma_raw_fmts[]`, `vpdma_misc_fmts[]`; descriptor constructors like `vpdma_add_*dtd/cfd/ctd`; list lifecycle helpers `vpdma_create_desc_list`, `vpdma_submit_descs`, `vpdma_list_cleanup`; firmware entrypoint `vpdma_load_firmware()`.
- Dependencies/integration: both VIP and VPE consume this API; it depends on `vpdma_priv.h` bitfield helpers and Linux DMA/firmware/platform APIs; it also reaches into client CSTAT registers to set line mode and frame-start source.
- Risks/study notes: `vpdma_update_dma_addr()` unmaps/remaps the whole list buffer on each update, so caller sequencing matters; `vpdma_hwlist_release()` assigns `priv = vpdma->hwlist_priv` instead of `vpdma->hwlist_priv[list_num]`, which looks like a visible bug; descriptor alignment is only WARNed, not enforced by allocator logic.
