# Research: sources/bpf-next/drivers/misc/bcm-vk/bcm_vk_sg.c

Source group: `group-002301-290d990e8ff3`
Grouped report: `Docs/researches/groups/group-002301-290d990e8ff3_research.md`

## `sources/bpf-next/drivers/misc/bcm-vk/bcm_vk_sg.c`
- Purpose: converts userspace buffer descriptors into DMA-mapped scatter-gather lists consumable by Valkyrie firmware, and frees them after completion.
- Key symbols: `bcm_vk_dma_alloc()` pins user pages with `get_user_pages_fast()`, coalesces contiguous DMA mappings into SG entries capped at `BCM_VK_MAX_SGL_CHUNK`, rewrites `_vk_data.address` to the coherent SG list DMA handle, and shrinks `_vk_data.size` to SG metadata size; `bcm_vk_sg_alloc/free()` wrap multi-plane handling.
- Dependencies/integration: called from `bcm_vk_write()` for `VK_FID_TRANS_BUF`; uses `_vk_data` and `struct bcm_vk_dma` from `bcm_vk_sg.h`, Linux DMA APIs, and the driver later optionally embeds SG data in-band into message blocks.
- Risks: failure paths are delicate: page pinning, DMA mapping, and coherent allocation must all unwind correctly. Partial failures free pages or mappings but rely on higher-level cleanup for already-prepared earlier planes. User memory pinning and DMA direction correctness are security/stability sensitive.
- Study notes: the SG list format written into coherent memory is little-endian-by-layout `u32` metadata followed by packed `_vk_data` entries; this file is key for understanding buffer-transfer ABI rewriting.
