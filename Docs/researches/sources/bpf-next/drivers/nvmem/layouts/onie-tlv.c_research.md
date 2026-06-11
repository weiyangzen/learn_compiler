# Research: sources/bpf-next/drivers/nvmem/layouts/onie-tlv.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/layouts/onie-tlv.c`
Purpose: layout parser for ONIE TLV EEPROM/NVMEM tables that validates header/CRC and creates named cells.

Important symbols: `onie_tlv_hdr` / `onie_tlv`; `onie_tlv_cell_name()` maps type codes to stable cell names; `onie_tlv_crc_is_valid()` checks the JAMCRC field; `onie_tlv_add_cells()` creates dynamic `nvmem_cell_info` entries, with MAC-address post-processing via `eth_addr_add()` for indexed reads.

Dependencies/integration: runs as an `nvmem_layout_driver`, consuming raw bytes through `nvmem_device_read()` and registering cells back into the provider with `nvmem_add_one_cell()`.

Risks/study notes: unknown TLV types are skipped, not fatal. The parser trusts declared `len` once bounds-checked against the overall table. CRC validation is mandatory before cell creation.
