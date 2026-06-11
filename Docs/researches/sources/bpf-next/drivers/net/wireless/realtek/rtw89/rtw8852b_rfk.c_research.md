# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_rfk.c

Source group: `group-002903-7e726c574696`
Grouped report: `Docs/researches/groups/group-002903-7e726c574696_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_rfk.c`
- Purpose: RF calibration and RF-channel-control engine for RTL8852B, covering RCK, DACK, RXDCK, IQK, DPK, TSSI, and RF bandwidth/channel programming.
- Important symbols/configuration: version/threshold macros such as `RTW8852B_IQK_VER`, `RTW8852B_DPK_VER`, `DPK_TXAGC_*`; calibration enums `rtw8852b_dpk_id`, `dpk_agc_step`, `rtw8852b_iqk_type`; extensive register tables and backup lists; exported top-level routines `rtw8852b_rck()`, `rtw8852b_dack()`, `rtw8852b_iqk()`, `rtw8852b_rx_dck()`, `rtw8852b_dpk()`, `rtw8852b_tssi()`, `rtw8852b_tssi_scan()`, `rtw8852b_set_channel_rf()`, `rtw8852b_rfk_chanctx_cb()`.
- Dependencies: `chan.h`, `coex.h`, `debug.h`, `mac.h`, `phy.h`, `reg.h`, shared/common headers, and RFK/table headers not shown here. Many flows notify BTC and stop/resume scheduler TX around calibration.
- Integration role: this is the hardware-facing calibration backend called by chip ops in `rtw8852b.c`. It also owns channel-context interactions for MCC and reuse/restore of DPK/TSSI state across channel changes.
- Risks: extremely timing-sensitive and stateful. The code mixes polling, delays, backup/restore, and raw register programming across both RF paths; failures can leave partial calibration state behind. Thresholds, group maps, and per-band/channel tables are heavily magic-number driven, so correctness is difficult to validate without vendor documentation and hardware traces.
- Study notes: follow the exported wrappers near the end rather than starting from the internal helpers. The internal naming is fairly systematic: `_iqk_*` for IQ calibration, `_dpk_*` for digital predistortion, `_tssi_*` for power-tracking alignment, and `_ctrl_*`/`_set_*` for RF channel/bandwidth programming.
