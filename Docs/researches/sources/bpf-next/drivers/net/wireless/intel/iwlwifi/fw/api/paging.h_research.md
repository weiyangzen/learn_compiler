# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/paging.h

Source group: `group-002805-13f50682cd15`
Grouped report: `Docs/researches/groups/group-002805-13f50682cd15_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/paging.h`
Single-purpose ABI header for firmware paging setup.

- Purpose: defines `iwl_fw_paging_cmd`, which tells firmware where paging blocks live in device-visible memory.
- Important symbols: `NUM_OF_FW_PAGING_BLOCKS` and `iwl_fw_paging_cmd` fields `flags`, `block_size`, `block_num`, `device_phy_addr[]`.
- Dependencies: only fixed-width little-endian types.
- Integration role: part of firmware bootstrap/runtime memory setup rather than WLAN feature control. Driver allocates paging blocks and sends their device physical addresses.
- Risks/study notes: the `device_phy_addr` array is fixed-size for 33 entries even if fewer blocks are active. The comment says “virtual addresses from device side”, so code using DMA/physical terminology should verify exact address-space expectations in callers.
