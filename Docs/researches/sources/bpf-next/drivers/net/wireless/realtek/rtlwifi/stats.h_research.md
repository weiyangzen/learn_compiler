# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/stats.h

Source group: `group-002879-983bcba12ef4`
Grouped report: `Docs/researches/groups/group-002879-983bcba12ef4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/stats.h`
Declares the shared PHY-stat helpers and smoothing-window constants. Key configuration is `PHY_RSSI_SLID_WIN_MAX`, `PHY_LINKQUALITY_SLID_WIN_MAX`, `PHY_BEACON_RSSI_SLID_WIN_MAX`, and `RX_SMOOTH_FACTOR`, which parameterize the logic in `stats.c`. Dependencies are just the rtlwifi types referenced by function prototypes. Integration role is as the public signal-processing interface for bus/chip-specific RX code. Study note: the tuning constants are part of driver behavior, not just convenience macros.
