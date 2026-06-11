# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_xgmac.h

Source group: `group-002463-ea012a1f58c4`
Grouped report: `Docs/researches/groups/group-002463-ea012a1f58c4_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_xgmac.h`
Small companion header defining only XGMAC dump sizing and loop-fault insert constants (`HNS_XGMAC_DUMP_NUM`, `HNS_XGMAC_NO_LF_RF_INSERT`, `HNS_XGMAC_LF_INSERT`). Its role is to give stable constants shared by the XGMAC implementation and its callers. Dependency surface is intentionally tiny; the real interface is built through `hns_xgmac_config()` in the `.c` file. Study note: this file signals that most XGMAC behavior is not exposed through a rich header API, but via function-pointer wiring in the MAC core.
