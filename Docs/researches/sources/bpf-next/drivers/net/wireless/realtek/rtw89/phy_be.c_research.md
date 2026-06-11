# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/phy_be.c

Source group: `group-002898-d488f651b9f5`
Grouped report: `Docs/researches/groups/group-002898-d488f651b9f5_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/phy_be.c`
Purpose: 802.11be-generation PHY support implementation. It supplies `rtw89_phy_gen_be` and `rtw89_phy_gen_be_v1`, defining register maps, init hooks, BB-wrap programming, BB gain-table decoding, channel-info setup, and tx-power programming for BE chips.

Important symbols/configuration:
- Static register-map descriptors populate `struct rtw89_ccx_regs`, `rtw89_physts_regs`, `rtw89_cfo_regs`, and `rtw89_bb_wrap_regs` for BE and BE v1.
- `rtw89_phy0_phy1_offset_be()` / `_be_v1()` encode which PHY register pages are duplicated per PHY and require a `0x1000` offset.
- `union rtw89_phy_bb_gain_arg_be` decodes `reg->addr` into packed fields (`type`, `path_bw`, `gain_band`, `cfg_type`) for BB gain-table parsing.
- `rtw89_phy_config_bb_gain_be()` is the key parser: validates BW/band/path, rejects flow-control address range `0xf9..0xfe`, dispatches to helpers for LNA/TIA gain error, replacement offset, and OP1dB extraction, and has a special direct-write case for `cfg_type == 15`.
- RF NCTL preinit differs between generations: `_be` touches GOTX/IQK/DPK/clock/reset CRs; `_be_v1` uses BE4 addresses and fewer writes.
- BB-wrap init zeroes per-MACID limit/path tables, clears TPU power tables, sets force bits off, configures FTM, optional listen-path enable, uplink power thresholds, and for `RTL8922D` programs RFSI/QAM/DPD/CIM3K threshold/control registers.
- Tx power by-rate programming is data-driven via `rtw89_byr_spec_be[]`, packing 4 signed 8-bit entries into each MAC register write.
- Tx power limit and RU limit fillers derive per-subchannel values from `rtw89_phy_read_txpwr_limit*()` based on channel bandwidth geometry, then stream packed pages to MAC power tables.

Dependencies:
- Includes `chan.h`, `debug.h`, `mac.h`, `phy.h`, `reg.h`.
- Relies on many register/mask constants from `reg.h`, tx-power readers from generic PHY code, and MAC helpers like `rtw89_mac_reg_by_idx()` / `rtw89_mac_txpwr_write32()`.
- Uses chip metadata (`chip_id`, `support_macid_num`, `rf_path_num`) and runtime state (`dbcc_en`, management channel lookup).

Integration role:
- This file is the BE implementation behind the generic hooks in `phy.h`.
- `rtw89_phy_gen_be` uses `cr_base = 0x20000`; `rtw89_phy_gen_be_v1` uses `cr_base = 0`, different physts/CCX/CFO maps, and a different PHY0/PHY1 page-offset rule.
- Exported helpers `rtw89_phy_bb_wrap_set_rfsi_ct_opt()` and `rtw89_phy_bb_wrap_set_rfsi_bandedge_ch()` are reused outside init for dynamic band-edge handling.

Risks:
- BB gain parsing depends on encoded register addresses; malformed tables or changed encodings will silently populate wrong gain arrays.
- Many loops assume exact struct size/page size correspondence; this is protected by `BUILD_BUG_ON`, but field-order changes are ABI-sensitive.
- Channel-offset arithmetic for tx-power limit filling uses fixed `ch +/- n` patterns; invalid channel inputs would propagate directly into table lookups.
- Several chip-specific branches are narrow and non-obvious (`RTL8922D` CID flush quirk, `RTL8922A` UL power init), so extending to new silicon variants is easy to get wrong.

Study notes:
- The two main themes are “descriptor tables for register layouts” and “packing calibration/power data into hardware page formats”.
- Compare `rtw89_phy_gen_be` vs `rtw89_phy_gen_be_v1` to see what actually changed between BE register generations.
