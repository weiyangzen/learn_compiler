# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_phy_lcn.h

Source group: `group-002780-2a60f5c2dfd0`
Grouped report: `Docs/researches/groups/group-002780-2a60f5c2dfd0_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_phy_lcn.h`
- Purpose: declares LCN-PHY table encoding macros and the LCN table API.
- Important symbols/configuration: `B43_LCNTAB{8,16,32}` encodes table/offset/width; `B43_LCNTAB_TX_GAIN_SIZE` fixes the expected gain-table length.
- Dependencies/integration: provides the interface used by LCN PHY init code and by any caller that needs raw LCN table access.
- Risks/study notes: like the other table headers, it exposes raw packed constants rather than typed descriptors; `B43_LCNTAB_TX_GAIN_SIZE` is central because multiple loops assume exactly 128 entries.
