# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_rfk.h

Source group: `group-002906-31f0d3551383`
Grouped report: `Docs/researches/groups/group-002906-31f0d3551383_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_rfk.h`

Purpose: public prototypes for RTL8852C RF-calibration/channel-control routines used by the chip glue layer and possibly shared RFK/coexistence code.

Important symbols/configuration:
- Exposes channel/RF control: `rtw8852c_set_channel_rf()`, `rtw8852c_mcc_get_ch_info()`.
- Exposes calibration entry points and trackers: `rtw8852c_rck()`, `rtw8852c_dack()`, `rtw8852c_iqk()`, `rtw8852c_rx_dck()`, `rtw8852c_rx_dck_track()`, `rtw8852c_dpk_init()`, `rtw8852c_dpk()`, `rtw8852c_dpk_track()`, `rtw8852c_tssi()`, `rtw8852c_tssi_scan()`, `rtw8852c_tssi_cont_en_phyidx()`.
- Exposes scan/LCK/channel-context hooks: `rtw8852c_wifi_scan_notify()`, `rtw8852c_lck_init()`, `rtw8852c_lck_track()`, `rtw8852c_rfk_chanctx_cb()`.

Dependencies/integration:
- Depends only on `core.h` types in the header itself.
- Serves as the interface boundary between `rtw8852c.c` and `rtw8852c_rfk.c`.

Risks:
- Small header, but its prototypes define the chip-specific RFK contract; mismatched signatures would break chip-op wiring.
- `phy`/`phy_idx` parameter naming is inconsistent across declarations, reflecting the mixed style in implementation.

Study notes:
- Use this header as the map of “callable RFK services” when navigating from `rtw8852c.c` into `rtw8852c_rfk.c`.
- Most functions here correspond directly to chip-op callbacks or RFK lifecycle steps.
