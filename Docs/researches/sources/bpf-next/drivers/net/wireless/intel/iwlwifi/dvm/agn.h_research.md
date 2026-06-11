# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/agn.h

Source group: `group-002801-859f9dc788a3`
Grouped report: `Docs/researches/groups/group-002801-859f9dc788a3_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/agn.h`
- Purpose: central DVM-mode public header for the `iwlwifi` AGN driver slice; exposes device configs, lifecycle hooks, RX/TX/scan/station/calibration entry points, status bits, and a small set of inline helpers/macros shared across the DVM implementation.
- Important symbols/configuration: queue constants (`IWLAGN_FIRST_AMPDU_QUEUE`, `IWL_AUX_QUEUE`), status bit indexes (`STATUS_*`), station state flags (`IWL_STA_*`), scan timing constants, and inline helpers such as `iwl_set_calib_hdr()`, `iwl_tx_status_to_mac80211()`, `iwl_is_tx_success()`, `iwl_sta_id()`, readiness/RF-kill checks, and `iwl_dvm_set_pmi()`.
- Dependencies: includes `iwl-config.h` and `dev.h`; relies heavily on types from mac80211/cfg80211 (`ieee80211_*`, `nl80211_band`) and transport/firmware abstractions defined elsewhere (`iwl_priv`, `iwl_trans`, `iwl_rxon_context`, `iwl_host_cmd`).
- Integration role: this is the cross-file contract tying together firmware command submission, RXON programming, runtime calibrations, aggregation, scan, BT coexistence, key/station management, debugfs, EEPROM/NVM parsing, and power-management state. `calib.c` and `debugfs.c` both use helpers and declarations from here.
- Risks: status flags are raw bit positions rather than typed enums, so misuse is easy; many helpers assume valid `priv` internals and correct call sequencing; station/key/scan interfaces expose many side-effect-heavy operations without local invariants in this header.
- Study notes: treat this as the DVM subsystem map. The most important clusters for this subset are calibration APIs, readiness/status helpers, station management APIs, and the TX status mapping helpers that bridge firmware result codes into mac80211 semantics.
