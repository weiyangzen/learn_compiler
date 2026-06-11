# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/bf.c

Source group: `group-002880-4694711edff0`
Grouped report: `Docs/researches/groups/group-002880-4694711edff0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/bf.c`
- Purpose: implements `rtw88` beamforming control, especially beamformee setup/teardown, MU/SU sounding configuration, CSI rate tuning, and MU group table programming.
- Important functions: `rtw_bf_assoc()` and `rtw_bf_disassoc()` manage per-vif beamformee role assignment and bookkeeping; `rtw_bf_enable_bfee_su()`/`rtw_bf_enable_bfee_mu()` program hardware registers for SU/MU beamformee mode; `rtw_bf_remove_bfee_*()` tears those settings down; `rtw_bf_phy_init()` initializes beamforming-related MAC/BB defaults; `rtw_bf_cfg_csi_rate()` adapts CSI report rate from RSSI.
- Dependencies: relies on `struct rtw_dev`, `struct rtw_vif`, `struct rtw_bfee`, chip limits from `rtwdev->chip`, mac80211 station/VHT capability state, and register helpers/macros from `reg.h`/`bf.h`. Actual chip-specific enablement is delegated via `rtw_chip_config_bfee()`.
- Integration role: sits between mac80211 association state and low-level beamforming hardware programming. It selects role/capability, updates shared `bf_info`, then either programs generic registers directly or dispatches chip hooks.
- Risks: `rtw_bf_assoc()` drops the RCU read lock before consuming `sta`/`vht_cap`, so the pointer lifetime is only safe if the surrounding mac80211 assumptions hold; `fixrate_en` is ignored in `rtw_bf_cfg_csi_rate()`; the low-RSSI branch appears to write `DESC_RATE54M` into the CSI rate field while returning `DESC_RATE24M`, which is worth verifying against hardware intent.
- Study notes: the role split is key. MU handling uses `REG_ASSOCIATED_BFMER0_INFO` plus GID/user-position tables, while SU uses one of two SU register slots tracked by `bfer_su_reg_maping`.
