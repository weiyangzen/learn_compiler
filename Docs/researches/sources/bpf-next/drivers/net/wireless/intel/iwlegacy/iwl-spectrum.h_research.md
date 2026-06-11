# Research: sources/bpf-next/drivers/net/wireless/intel/iwlegacy/iwl-spectrum.h

Source group: `group-002800-d4a7ac558300`
Grouped report: `Docs/researches/groups/group-002800-d4a7ac558300_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/iwl-spectrum.h`
- Purpose: defines compact 802.11h/spectrum-measurement report/request structs and bitfields used by the legacy driver.
- Important symbols/configuration: `IEEE80211_BASIC_MAP_*`, `IEEE80211_MEASUREMENT_*`, report types (`IEEE80211_REPORT_BASIC/CCA/RPI`), and packed structs `ieee80211_basic_report` / `ieee80211_measurement_params`.
- Dependencies/integration: standalone protocol-layout header; likely used where spectrum notifications/measurements are parsed or emitted.
- Risks/study notes: purely binary/protocol definitions, so packing and field widths matter. There is no behavior here; study should focus on how these structs line up with firmware/mac80211 paths elsewhere.
