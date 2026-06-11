# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/Makefile

Source group: `group-002463-ea012a1f58c4`
Grouped report: `Docs/researches/groups/group-002463-ea012a1f58c4_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/Makefile`
Builds the newer HNS3 driver family, not the legacy HNS DSAF driver above. Important configuration points are include-path injection for shared headers, object composition for `hnae3.o`, `hns3.o`, `hclge.o`, `hclgevf.o`, and optional DCB pieces controlled by `CONFIG_HNS3_DCB`. Integration role: it shows the HNS3 stack split into framework (`hnae3`), PF/VF implementations, common mailbox/RSS/stats helpers, and the netdev frontend. Study note: in this work item it mainly marks a generation boundary between legacy `hns/` code and HNS3 `hns3/` code.
