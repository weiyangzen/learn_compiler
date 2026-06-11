# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.h

Source group: `group-002908-42156efdf649`
Grouped report: `Docs/researches/groups/group-002908-42156efdf649_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.h`
Purpose is a declaration-only hub for RTL8852C static calibration/config tables shared by implementation files. Important exported symbols are the PHY/RF tables (`rtw89_8852c_phy_*`), TSSI bandwidth table, TX power tracking config, and default RFE params; all types come from `core.h`. Integration role is purely ABI/linkage: any 8852C driver code can bind to these chip-specific tables without including table definitions here; risk is tight coupling to exact struct layouts in `core.h` and missing definitions elsewhere causing link failures rather than compile errors.
