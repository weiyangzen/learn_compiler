# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_common/hclge_comm_rss.c

Source group: `group-002464-8e01288a4315`
Grouped report: `Docs/researches/groups/group-002464-8e01288a4315_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_common/hclge_comm_rss.c`
- Purpose: shared RSS configuration logic: default tuple policy, shadow RSS state initialization, TC-mode packing, hash key programming, indirection-table programming, ethtool tuple translation, and hash-algorithm selection.
- Important symbols: `hclge_comm_rss_init_cfg()` allocates and seeds `struct hclge_comm_rss_cfg`; `hclge_comm_set_rss_hash_key()`, `hclge_comm_set_rss_indir_table()`, `hclge_comm_set_rss_input_tuple()`, and `hclge_comm_set_rss_tc_mode()` push settings to firmware; `hclge_comm_init_rss_tuple_cmd()` translates ethtool flow settings into hardware fields.
- Dependencies/integration: depends on `ae_dev->dev_specs.rss_ind_tbl_size`, `ae_dev->dev_version`, `handle->kinfo.rss_size`, and HCLGE RSS opcodes from `hclge_comm_cmd.h`; uses ethtool `RXH_*` flags and flow-type constants as the user-facing API layer.
- Behavior notes: devices `>= V2` default to `HCLGE_COMM_RSS_HASH_ALGO_SIMPLE` instead of Toeplitz; IPv6 SCTP on `<= V2` forbids L4 port hashing and uses `HCLGE_COMM_RSS_INPUT_TUPLE_SCTP_NO_PORT`; hash keys are programmed in 16-byte chunks via repeated `HCLGE_OPC_RSS_GENERIC_CONFIG`; indirection entries are written in blocks of 16 with high queue-id bits packed separately.
- Risks/study notes: `hclge_comm_set_rss_indir_table()` assumes `rss_ind_tbl_size` is an exact multiple of `HCLGE_COMM_RSS_CFG_TBL_SIZE`; TQP IDs wider than 8 bits require the extra MSB packing path, so that format is hardware-sensitive; the module keeps a shadow copy of key/indir/tuple state and updates it only after successful firmware programming.
