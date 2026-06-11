# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/paging.c

Source group: `group-002807-25a6eda25fd6`
Grouped report: `Docs/researches/groups/group-002807-25a6eda25fd6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/paging.c`
- Purpose: allocates DMA-backed paging buffers, copies paged firmware image sections into them, and informs firmware of paging block addresses.
- Important symbols/configuration: `iwl_free_fw_paging()`, `iwl_init_paging()`, helpers `iwl_alloc_fw_paging_mem()`, `iwl_fill_paging_mem()`, `iwl_send_paging_cmd()`, plus constants from `img.h` such as `PAGING_BLOCK_SIZE`, `NUM_OF_PAGE_PER_GROUP`, and the separator markers.
- Dependencies/integration: consumes `struct fw_img` section layout, runtime paging DB storage, DMA map/unmap primitives, and sends `FW_PAGING_BLOCK_CMD` through the transport.
- Risks: paging assumes a specific firmware section order around `PAGING_SEPARATOR_SECTION`; copy logic uses block-sized increments and validates the last block carefully, so section-length inconsistencies abort and free all paging state.
- Study notes: paging is disabled entirely for `gen2` transports here. The CSS block is treated as paging block 0 and gets a smaller 4K allocation.
