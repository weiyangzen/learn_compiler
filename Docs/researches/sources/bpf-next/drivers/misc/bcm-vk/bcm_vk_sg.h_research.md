# Research: sources/bpf-next/drivers/misc/bcm-vk/bcm_vk_sg.h

Source group: `group-002301-290d990e8ff3`
Grouped report: `Docs/researches/groups/group-002301-290d990e8ff3_research.md`

## `sources/bpf-next/drivers/misc/bcm-vk/bcm_vk_sg.h`
- Purpose: declares DMA SG bookkeeping structs and the internal `_vk_data` descriptor format used for transfer messages.
- Key symbols: `struct bcm_vk_dma` stores pinned pages, coherent SG list pointer/length, DMA handle, and direction; `_vk_data` is a packed `{ u32 size; u64 address; }` tuple; `SGLIST_*` offsets define the in-memory SG header layout.
- Dependencies/integration: used by both message transport and SG conversion code; included by `bcm_vk_msg.h` so work entries can embed DMA state.
- Risks: `_vk_data` is packed and contains a 64-bit field, so callers use unaligned helpers; direct field access in other code must respect that ABI.
- Study notes: this header documents the exact SG list wire format better than the implementation comments elsewhere.
