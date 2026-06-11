# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/table.c

Source group: `group-002869-60a6ed40fa8e`
Grouped report: `Docs/researches/groups/group-002869-60a6ed40fa8e_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/table.c`
- Purpose: compiled-in hardware initialization tables for RTL8192DU MAC/BB/RF/AGC programming.
- Important symbols/config: arrays such as `rtl8192du_phy_reg_2tarray`, `rtl8192du_phy_reg_array_pg`, `rtl8192du_radio{a,b}_2tarray`, internal-PA variants, `rtl8192du_mac_2tarray`, and AGC tables for generic/2G/5G modes.
- Dependencies: consumed by `phy.c` and `rf.c`; lengths are declared in `table.h`.
- Integration role: replaces external text/header blobs with static C data so init code can replay register/value pairs directly.
- Risks: almost entirely opaque magic constants. Any mismatch between array contents, declared lengths, or replay logic in `phy.c`/`rf.c` will fail at runtime with little local validation.
- Study notes: treat this as data, not control flow. The useful mapping is which array each init path chooses in `phy.c` and `rf.c`.
