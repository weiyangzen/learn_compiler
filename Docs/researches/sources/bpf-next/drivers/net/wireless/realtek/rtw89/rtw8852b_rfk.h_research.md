# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_rfk.h

Source group: `group-002903-7e726c574696`
Grouped report: `Docs/researches/groups/group-002903-7e726c574696_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_rfk.h`
- Purpose: public prototype header for the 8852B RFK/calibration and RF channel-control routines.
- Important symbols: declarations for `rtw8852b_rck`, `rtw8852b_dack`, `rtw8852b_iqk`, `rtw8852b_rx_dck`, `rtw8852b_dpk`, `rtw8852b_tssi`, `rtw8852b_tssi_scan`, `rtw8852b_wifi_scan_notify`, `rtw8852b_set_channel_rf`, `rtw8852b_mcc_get_ch_info`, and `rtw8852b_rfk_chanctx_cb`.
- Dependencies: `core.h`.
- Integration role: exposes the RFK implementation to `rtw8852b.c` and any other 8852B units that need explicit calibration or RF channel programming hooks.
- Risks: thin declaration layer only; any signature drift between this header and `rtw8852b_rfk.c` would break callers immediately.
- Study notes: the function list is a good summary of the RFK surface area actually consumed by higher layers.
