# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_debugfs.h

Source group: `group-002464-8e01288a4315`
Grouped report: `Docs/researches/groups/group-002464-8e01288a4315_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_debugfs.h`
- Purpose: small metadata header supporting debugfs tree construction and command dispatch.
- Important symbols: `struct hns3_dbg_data` carries `{handle, cmd, qid}` into seqfile handlers; `enum hns3_dbg_dentry_type` names the top-level debugfs subdirectories; `struct hns3_dbg_cmd_info` binds command names to `enum hnae3_dbg_cmd`, a directory slot, and an initializer; `struct hns3_dbg_cap_info` pairs printable capability names with `HNAE3_DEV_CAP_BITS`.
- Dependencies/integration: tightly coupled to `hnae3.h` for debug command enums and capability bits, and to `hns3_debugfs.c` which instantiates the metadata tables and uses the size limits.
- Configuration details: `HNS3_DBG_ITEM_NAME_LEN` and `HNS3_DBG_FILE_NAME_LEN` bound printed item names and generated file names.
- Risks/study notes: the small fixed filename buffer (`16`) constrains generated per-queue debugfs names; this header is not complex, but it codifies the table-driven shape of the entire debugfs interface.
