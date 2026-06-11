# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/rxon.c

Source group: `group-002803-5f802870e3bc`
Grouped report: `Docs/researches/groups/group-002803-5f802870e3bc_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/rxon.c`
- Purpose: builds, validates, and commits RXON/RXON_ASSOC firmware configuration for channel/band/association/HT/QoS/beacon/timing state across BSS and PAN contexts.
- Important symbols/configuration: `iwl_connection_init_rx_config()` seeds staging RXON state from vif type; `iwlagn_commit_rxon()` is the main staging->firmware commit path; `iwlagn_rxon_disconn()` and `iwlagn_rxon_connect()` handle the two-phase full retune flow; `iwl_send_rxon_timing()` programs beacon/DTIM timing; `_iwl_set_rxon_ht()` encodes HT40/protection/channel placement flags; `iwl_check_rxon_cmd()` enforces firmware-valid flag combinations.
- Dependencies: depends on station/key restoration from `sta.c`, scan completion callbacks from `scan.c`, HT/power/calibration helpers, mac80211 `bss_conf`/`conf`, and per-context staging vs active state in `struct iwl_rxon_context`.
- Integration role: authoritative configuration layer for association state. It decides when a lightweight `RXON_ASSOC` update is sufficient versus when a full unassoc/reassoc retune is required, and restores stations/WEP keys after the firmware clears them.
- Risks: ordering is critical: disassociate -> restore station tables/keys -> timing/QoS/beacon -> associate. A mistaken full-vs-assoc decision can clear firmware state unexpectedly. Beacon-interval sharing between PAN/BSS contexts and deferred TX power application during scan/channel changes are subtle.
- Study notes: track `ctx->staging` vs `ctx->active` carefully. `iwlagn_mac_config()` handles global channel/SMPS/power updates, while `iwlagn_bss_info_changed()` handles per-vif association/protection/beacon changes.
