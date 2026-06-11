# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_api_cmd.h

Source group: `group-002468-6934cd746404`
Grouped report: `Docs/researches/groups/group-002468-6934cd746404_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_api_cmd.h`
- Hardware-facing header for the API command engine: register bitfield macros, chain types, cell/status structs, chain context structs, and public init/write/free prototypes.
- Important symbols are the `HINIC_API_CMD_*` field macros, `enum hinic_api_cmd_chain_type`, `struct hinic_api_cmd_status`, `struct hinic_api_cmd_cell`, `struct hinic_api_cmd_cell_ctxt`, and `struct hinic_api_cmd_chain`.
- Integration role is to define the software view of the command-ring hardware ABI used by `hinic_hw_api_cmd.c`.
- Risk is high for compatibility: bitfield macros encode exact CSR layout, and `struct hinic_api_cmd_cell` mirrors on-device descriptor format, including big-endian expectations and 64-bit DMA addresses.
