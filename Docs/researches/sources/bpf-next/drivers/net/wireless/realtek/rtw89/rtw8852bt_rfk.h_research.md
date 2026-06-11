# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bt_rfk.h

Source group: `group-002905-a6ff3f0af1b2`
Grouped report: `Docs/researches/groups/group-002905-a6ff3f0af1b2_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bt_rfk.h`
- Purpose: public prototype header for 8852BT RFK/calibration and RF-channel control routines.
- Important symbols: declarations for exported flows including `rck`, `dack`, `iqk`, `rx_dck`, `dpk_init`, `dpk`, `dpk_track`, `tssi`, `tssi_scan`, `wifi_scan_notify`, `set_channel_rf`, `mcc_get_ch_info`, and `rfk_chanctx_cb`.
- Dependencies: `core.h` for `rtw89_dev`, `rtw89_chan`, `rtw89_phy_idx`, `rtw89_chanctx_idx`, and chanctx state types.
- Integration role: bridges `rtw8852bt.c` and any other callers to the RFK implementation without exposing internal helpers.
- Risks: interface breadth is large; changes here ripple into chip ops and scan/MCC flows quickly.
- Study notes: use this as the exported function map for the much larger `rtw8852bt_rfk.c`.
