# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bt_rfk.c

Source group: `group-002905-a6ff3f0af1b2`
Grouped report: `Docs/researches/groups/group-002905-a6ff3f0af1b2_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bt_rfk.c`
- Purpose: RTL8852BT RF calibration/control implementation. The visible file covers RCK, DACK, RXDCK, IQK, DPK, TSSI, RF bandwidth/channel programming, MCC bookkeeping, and chanctx callbacks.
- Important symbols/configuration: version constants like `RTW8852BT_RXDCK_VER`, `RTW8852BT_IQK_VER`, `RTW8852BT_DPK_VER`; enums for RF mode, DPK IDs/steps, IQK types, ADC/DAC clocks; backup register lists; many exported entrypoints such as `rtw8852bt_rck`, `rtw8852bt_dack`, `rtw8852bt_iqk`, `rtw8852bt_rx_dck`, `rtw8852bt_dpk`, `rtw8852bt_tssi`, `rtw8852bt_set_channel_rf`.
- Dependencies: `chan.h`, coexistence, debug, firmware, MAC, PHY, register definitions, `rtw8852bt_rfk_table.h`, and common 8852B helpers. It also consumes deep `rtw89_dev` state (`dpk`, `dack`, `iqk`, `tssi`, `efuse`, `fem`, `rfk_mcc`, `btc`).
- Integration role: this is the algorithmic backend behind chip-op callbacks registered in `rtw8852bt.c`. It coordinates calibration with traffic stop/resume and BT coexistence notifications.
- Notable implementation patterns: heavy save/restore of BB/RF/KIP registers; calibration is path-aware and DBCC-aware via `_kpath`; DPK maintains per-path backup slots and reload checks by channel; TSSI caches alignment data by path/band/channel and reuses parser-driven register tables; channel control updates both “DAV” and “V1” RF register spaces.
- Risks: extremely order-sensitive hardware state machine code with pervasive magic values, polling timeouts, and mutable shared state. Failure handling is mostly “mark fail / bypass / debug log,” so subtle partial-calibration states are plausible. Several helpers use path/phy/channel-context interactions that are easy to regress.
- Study notes: best entrypoints for understanding are `rtw8852bt_iqk`, `rtw8852bt_dpk`, `rtw8852bt_tssi`, and `rtw8852bt_set_channel_rf`; then drill into `_doiqk`, `_dpk_cal_select`, `_tssi_alimentk`, and `_ctrl_ch/_ctrl_bw`.
