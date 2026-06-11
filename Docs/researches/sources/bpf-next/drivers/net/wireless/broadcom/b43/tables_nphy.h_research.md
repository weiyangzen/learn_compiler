# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_nphy.h

Source group: `group-002780-2a60f5c2dfd0`
Grouped report: `Docs/researches/groups/group-002780-2a60f5c2dfd0_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_nphy.h`
- Purpose: declares the N-PHY table API, table-address encoding macros, fixed table sizes, and small data structures shared with the N-PHY implementation.
- Important symbols/configuration: `B43_NTAB{8,16,32}` packs table number, offset, and width into one `u32`; structs such as `nphy_txiqcal_ladder`, `nphy_rf_control_override_rev{2,3,7}`, and `nphy_gain_ctl_workaround_entry` describe calibration and RF override layouts consumed by `tables_nphy.c`.
- Dependencies/integration: included by N-PHY code and any caller needing table offsets or exported calibration arrays like `tbl_iqcal_gainparams`, `ladder_lo`, `tbl_tx_filter_coef_rev4`, or gain/RF workaround lookups.
- Risks/study notes: the header exposes many raw numeric table IDs/sizes instead of stronger typed enums; `b43_nphy_get_gain_ctl_workaround_ent()` returns a writable global entry, matching the implementation’s mutable behavior; size macros are part of the hardware-facing contract and must track array lengths exactly.
