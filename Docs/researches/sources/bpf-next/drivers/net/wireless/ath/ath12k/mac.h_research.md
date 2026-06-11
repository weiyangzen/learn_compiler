# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/mac.h

Source group: `group-002741-0b2189fef0fb`
Grouped report: `Docs/researches/groups/group-002741-0b2189fef0fb_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/mac.h`
- Purpose: public MAC-layer header for ath12k; defines driver/mac80211 interface surface, policy constants, capability helpers, and the large set of `ath12k_mac_*` entry points used across scan, vdev, station, channel, MLO, and regulatory flows.
- Important symbols/config: keepalive overrides (`ATH12K_KEEPALIVE_*`), peer kickout threshold, link ID constants (`ATH12K_DEFAULT_LINK_ID`, `ATH12K_FIRST_SCAN_LINK`), bandwidth/GI/LTF enums, `ath12k_reg_tpc_power_info`, HE capability bit extractors, and the `ath12k_mac_op_*` prototypes that map almost 1:1 to `mac80211` callbacks.
- Dependencies/integration/risk notes: depends on `mac80211`, `cfg80211`, and `wmi.h`; this is effectively the ABI between ath12k core/mac files and the rest of the driver. Header changes are high blast-radius, especially around MLO link accounting, rate/bandwidth conversion, and regulatory/TPC helpers; study it as the index of what `mac.c` must implement and what other subsystems call.
