# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/scan.h

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/scan.h`
- Purpose: public scan API and scan-state definitions for the MLD opmode.
- Important symbols: exported entry points for regular/scheduled/internal MLO scan start/stop and notification handling; `iwl_mld_scan_max_template_size()` computes probe-template payload budget against `SCAN_OFFLOAD_PROBE_REQ_SIZE`.
- Configuration/state: `enum iwl_mld_scan_status`, scheduled-scan pass-all state enum, `enum iwl_mld_traffic_load`, and `struct iwl_mld_scan` define restart-cleared vs restart-persistent scan state through `struct_group(zeroed_on_hw_restart, ...)`.
- Integration role: consumers in the rest of the driver rely on `mld->scan` for UID tracking, passive 6 GHz scan timing, traffic load, and firmware command buffer metadata.
- Study notes: this header is the quickest map for which scan fields survive firmware restart and which notifications/mac80211 callbacks scan.c is expected to drive.
