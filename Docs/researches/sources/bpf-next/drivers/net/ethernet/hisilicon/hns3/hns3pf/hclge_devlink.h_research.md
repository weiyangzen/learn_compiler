# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_devlink.h

Source group: `group-002466-8243ecbb5601`
Grouped report: `Docs/researches/groups/group-002466-8243ecbb5601_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_devlink.h`
- Purpose: header for devlink glue.
- Important symbols: `HCLGE_DEVLINK_FW_SCC_LEN`, `struct hclge_devlink_priv { struct hclge_dev *hdev; }`, and init/uninit prototypes.
- Dependencies: `hclge_main.h`.
- Integration role: defines the `devlink_priv()` payload used by `hclge_devlink.c`.
- Risks: minimal; just shared declarations.
- Study notes: this is a thin companion header, not a policy file.
