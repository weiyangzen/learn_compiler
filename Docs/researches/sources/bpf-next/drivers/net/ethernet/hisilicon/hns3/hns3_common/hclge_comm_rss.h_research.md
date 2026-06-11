# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_common/hclge_comm_rss.h

Source group: `group-002464-8e01288a4315`
Grouped report: `Docs/researches/groups/group-002464-8e01288a4315_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_common/hclge_comm_rss.h`
- Purpose: defines RSS-related constants, command payload structs, shadow configuration state, and exported helper prototypes shared by PF/VF RSS code.
- Important symbols: `struct hclge_comm_rss_cfg` is the software shadow state; `struct hclge_comm_rss_tuple_cfg` and `struct hclge_comm_rss_input_tuple_cmd` represent tuple enable bits; `struct hclge_comm_rss_ind_tbl_cmd`, `struct hclge_comm_rss_tc_mode_cmd`, and `struct hclge_comm_rss_config_cmd` are firmware payload layouts.
- Configuration/ABI details: hash algorithms (`TOEPLITZ`, `SIMPLE`, `SYMMETRIC`), fixed key size (`40` bytes), indirection-table block size (`16` entries), queue-id bit widths, and TC-mode field masks/shifts are all encoded here.
- Dependencies/integration: layered directly on `hnae3.h` and `hclge_comm_cmd.h`; consumers in `hclge_comm_rss.c` and higher-level AE ops use these definitions to marshal ethtool-facing state into descriptors.
- Risks/study notes: all masks/shifts are packetized hardware fields, so incorrect edits would silently corrupt firmware command encoding; `rss_indirection_tbl` is an external allocation owned outside the struct, so lifetime and cleanup are not self-contained here.
