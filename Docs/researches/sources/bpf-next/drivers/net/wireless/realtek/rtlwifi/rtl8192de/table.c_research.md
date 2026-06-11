# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/table.c

Source group: `group-002868-703b851e64a7`
Grouped report: `Docs/researches/groups/group-002868-703b851e64a7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/table.c`
- Purpose: generated/static register initialization blobs for MAC, PHY, AGC, and RF programming.
- Important symbols/config: exported arrays such as `rtl8192de_phy_reg_2tarray`, `rtl8192de_phy_reg_array_pg`, `rtl8192de_radio[a|b]_2tarray`, internal-PA RF variants, `rtl8192de_mac_2tarray`, and AGC tables for generic/2G/5G.
- Dependencies: array sizes come from `table.h`; values are consumed by PHY/RF init code in `phy.c` and `rf.c`.
- Integration role: these tables are effectively firmware-like hardware scripts embedded in the driver and replayed during bring-up and band-specific AGC loading.
- Risks: opaque magic constants, ordering-sensitive sequences, duplicated near-identical RF arrays, and no inline semantic annotation; any manual edit is high-risk.
- Study notes: compare the `_int_paarray` variants against the default arrays to see how internal 5G PA boards diverge.
