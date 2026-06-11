## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/phy.h`
Purpose: central PHY-layer interface/header for `rtw89`, combining register/address helpers, PHY/RF/BB constants, per-generation capability tables, data-layout structs for tx power and gain tables, and the public API used by implementation files.

Important symbols/configuration:
- Address/mask helpers: `RTW89_BBMCU_ADDR_OFFSET`, `RTW89_RF_ADDR_ADSEL_MASK`, `get_phy_*`/`get_phy_cond_*`, `phy_div()`.
- Rate masks encode supported legacy/HT/VHT/HE/EHT MCS bitmaps, e.g. `RA_MASK_*`.
- Tuning thresholds are hard-coded here for CFO tracking, antenna diversity, CCX/environment monitor, DIG, PD thresholding, and EDCCA.
- `enum rtw89_phy_c2h_*`, `enum rtw89_phy_status_ie_type`, `enum rtw89_phy_status_bitmap` define firmware-to-host PHY message classes and PHY status parsing IDs.
- Generation abstraction is `struct rtw89_phy_gen_def`: per-chip hooks for CR base, CCX/physts/CFO register maps, PHY0/PHY1 offset calculation, BB gain config, BB wrap/channel-info init, and tx power programming.
- Tx-power table layouts differ by generation: `rtw89_txpwr_limit_ax/be`, `rtw89_txpwr_limit_ru_ax/be`, with page-size constants guarded by `BUILD_BUG_ON` in implementations.
- Inline wrappers like `rtw89_phy_write32()` add `phy->cr_base`; conversions like `rtw89_phy_txpwr_rf_to_bb()` depend on chip power-factor fields.

Dependencies:
- Pulls in `core.h`; most enums/struct fields depend on types defined there (`rtw89_dev`, `rtw89_chip_info`, `rtw89_chan`, `rtw89_reg*_def`, NSS/rate enums, RX types, etc.).
- Inline accessors rely on lower-level MMIO helpers `rtw89_write*`/`rtw89_read*`.
- Exported APIs are consumed by PHY init, tx power, RFK, RA, coexistence, and power-save flows.

Integration role:
- This is the contract layer between generic PHY code and chip/gen-specific implementations like `phy_be.c`.
- `rtwdev->chip->phy_def` selects runtime behavior; most callers should use the inline wrappers/hooks instead of hard-coding generation-specific addresses.
- RFK table macros (`RTW89_DECL_RFK_*`) define a data-driven mini-ABI for RF calibration scripts.

Risks:
- Heavy reliance on packed bitfields/macros means wrong enum values or page sizes can silently corrupt MMIO programming.
- Many defaults in subband mapping helpers fall back to 2G; unexpected enum values may degrade behavior rather than fail loudly.
- Function pointers in `rtw89_phy_gen_def` are assumed non-null for several operations (`preinit_rf_nctl`, tx power setters).

Study notes:
- Read this header as the taxonomy for the PHY subsystem: first constants/enums, then table/struct layouts, then inline access shims, then exported workflows.
- Track which APIs are generic versus generation-specific via `rtw89_phy_gen_ax/be/be_v1`.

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

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/ps.c`
Purpose: power-save and P2P NOA implementation for `rtw89`. It manages leisure power save (LPS), idle power save (IPS), low-power HCI transitions, firmware leave/enter checks, coexistence-triggered exits, and P2P notice-of-absence scheduling.

Important symbols/configuration:
- `rtw89_fw_receive_lps_h2c_check()` validates firmware acknowledgement for leave-LPS H2C via C2H register polling when feature `LPS_DACK_BY_C2H_REG` exists; failures increment `ps_hang_cnt` and can trigger SER after `RTW89_PS_HANG_MAX_CNT`.
- `rtw89_fw_leave_lps_check()` polls `mac->ps_status` until the target MACID’s power-enable bits clear; timeout also feeds the hang counter/SER path.
- `rtw89_ps_power_mode_change_with_hci()` is the careful host-interface transition path: stop queues, flush TX work, pause HCI, switch MAC/HCI mode, resume, then schedule NAPI on exit.
- `__rtw89_enter_ps_mode()` / `__rtw89_leave_ps_mode()` gate low-power mode by `rtwdev->ps_mode` and `RTW89_FLAG_LOW_POWER_MODE`.
- LPS entry/exit is per-link: `__rtw89_enter_lps_link()` sends firmware LPS parameters and optional beacon-tracking power level; `__rtw89_leave_lps()` sends active-mode params, validates firmware/hardware acknowledgement, restores coexistence radio state, and runs digital power compensation.
- `rtw89_enter_lps()` sets `RTW89_FLAG_LEISURE_PS`, programs all links, sends RF/ch-info/ML info H2Cs depending on firmware feature support, then may enter host PS mode unless P2P client role forbids it.
- `rtw89_leave_lps()` clears leisure PS, exits host PS mode, reinitializes PHY DM, leaves LPS for eligible links, and re-enables TRX protect.
- IPS is coarser: `rtw89_enter_ips()` sets inactive-PS flag, de-inits all VIF links, and stops core; `rtw89_leave_ips()` restarts core, reapplies channel, reinits VIF links, and clears the flag.
- P2P support includes NOA teardown/update via firmware H2Cs, NOA IE builder helpers (`renew`, `append`, `fetch`), and “NOA once” delayed-work logic that tracks a single finite absence window via TSF math and toggles beacon filtering.

Dependencies:
- Includes channel/coex/core/debug/fw/mac/phy/ps/reg/ser/util headers.
- Depends on firmware feature flags/H2C-C2H helpers, MAC power-state registers, SER notification, ieee80211 queue control, NAPI, wiphy delayed work, TSF reads, and VIF/link iterators/macros.

Integration role:
- Bridges mac80211 power-save state, Realtek firmware control messages, hardware MAC power gating, coexistence policy, and PHY reinitialization.
- `rtw89_recalc_lps()` acts as policy logic: LPS is only enabled for exactly one station-mode VIF with `vif->cfg.ps`, and is disabled in MCC entity mode.

Risks:
- Error handling is asymmetric: some firmware/HW check failures only log and increment hang counters; callers of `__rtw89_leave_lps()` ignore return values because helpers are `void`/internal.
- Concurrency is delicate around flags, workqueues, and RCU dereferences; most public transitions require `lockdep_assert_wiphy`.
- NOA-once TSF calculations clamp to `UINT_MAX` jiffies-convertible delays; very large or malformed descriptors fall back to immediate disable/reset behavior.
- `rtw89_recalc_lps()` disables LPS whenever any non-station VIF exists, which is simple but restrictive.

Study notes:
- Separate three layers when reading: host-interface power mode, per-link firmware LPS, and full device IPS.
- The P2P NOA code is split between firmware programming (`rtw89_fw_h2c_p2p_act`) and local beacon-filter timing via delayed work.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/ps.h`
Purpose: public header for the power-save subsystem, exposing LPS/IPS/P2P power-save entry points and two tiny helpers that key IPS off mac80211 hardware idle flags.

Important symbols/configuration:
- Declares LPS/IPS transitions: `rtw89_enter_lps()`, `rtw89_leave_lps()`, `__rtw89_enter_ps_mode()`, `__rtw89_leave_ps_mode()`, `rtw89_enter_ips()`, `rtw89_leave_ips()`.
- Declares coexistence/P2P helpers: `rtw89_set_coex_ctrl_lps()`, `rtw89_process_p2p_ps()`, `rtw89_p2p_disable_all_noa()`, NOA IE builder APIs, and NOA-once lifecycle/recalc helpers.
- Inline `rtw89_leave_ips_by_hwflags()` and `rtw89_enter_ips_by_hwflags()` use `hw->conf.flags & IEEE80211_CONF_IDLE`; entry is suppressed while `rtwdev->scanning` is true.

Dependencies:
- Uses `rtw89_dev`, `rtw89_vif`, `rtw89_vif_link`, `ieee80211_bss_conf`, and `ieee80211_hw` from included headers elsewhere.
- Tied to mac80211 idle-state semantics via `IEEE80211_CONF_IDLE`.

Integration role:
- Small contract layer consumed by the rest of the driver; exposes only control-flow hooks, not state structures.
- The inline helpers let call sites centralize the “idle but not scanning” IPS policy without duplicating checks.

Risks:
- Public API exposes internal-style functions (`__rtw89_*ps_mode`) alongside higher-level ones; callers need discipline about lock/context requirements, which are not documented here.
- Header carries no comments about required locking or allowed call contexts.

Study notes:
- Use this file as the index for PS functionality, then map each declaration to `ps.c` for behavior.
- The two inline helpers show the intended default policy boundary for idle power save.
