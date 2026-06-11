# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/Kconfig

Source group: `group-002752-0e13ad6937cf`
Grouped report: `Docs/researches/groups/group-002752-0e13ad6937cf_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/Kconfig`
- Purpose: build-time feature matrix for ath9k, ath9k_htc, ath9k common/hardware components, debug support, DFS, WoW, rfkill, spectral scan, RNG, and EEPROM-loader variants.
- Important configuration: `ATH9K`, `ATH9K_PCI`, `ATH9K_AHB`, `ATH9K_HTC` choose bus/driver families; `ATH9K_DEBUGFS`, `ATH9K_TX99`, `ATH9K_DFS_CERTIFIED`, `ATH9K_WOW`, `ATH9K_CHANNEL_CONTEXT`, `ATH9K_COMMON_SPECTRAL` gate optional features and code size.
- Dependencies/integration: pulls in `MAC80211`, `HAS_DMA`, `PCI`, `USB`, `OF`, `PM`, `DEBUG_FS`, `CFG80211_CERTIFICATION_ONUS`, `RFKILL`, `HW_RANDOM`, `RELAY`; several options `select` shared ath/mac80211 components.
- Risks: multiple options are certification- or platform-sensitive (`TX99`, `DFS_CERTIFIED`, WoW, rfkill polling). Enabling them changes operational behavior, not just diagnostics. `ATH9K_DFS_CERTIFIED` is explicitly a build-time policy gate, not runtime detection.
- Study notes: this file explains why some source files are conditionally compiled and which runtime features are intentionally locked behind kernel config rather than device capability probing.
