# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_rfk.h

Source group: `group-002901-a46e95381aea`
Grouped report: `Docs/researches/groups/group-002901-a46e95381aea_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_rfk.h`
- Purpose: prototype header for the RTL8852A RF calibration/TSSI entrypoints.
- Important symbols: declarations for `rtw8852a_rck`, `rtw8852a_dack`, `rtw8852a_iqk`, `rtw8852a_rx_dck`, `rtw8852a_dpk`, `rtw8852a_dpk_track`, `rtw8852a_tssi`, `rtw8852a_tssi_scan`, `rtw8852a_tssi_track`, `rtw8852a_wifi_scan_notify`.
- Dependencies: includes `core.h` for driver/device/channel-context types.
- Integration role: forms the callable surface used by `rtw8852a.c` chip ops and other chip-level orchestration code; it cleanly separates high-level chip binding from RFK implementation internals.
- Risks: minimal by itself, but its prototype set reveals that calibration is split across channel-context-aware entrypoints, so caller sequencing matters.
- Study notes: useful as a compact map of the supported calibration lifecycle: initial RCK/DACK, per-channel IQK/RXDCK/DPK, runtime DPK/TSSI tracking, and scan notifications.
