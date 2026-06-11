# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/thermal.h

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/thermal.h`
- Purpose: public thermal API and optional cooling-device state definition.
- Important symbols: `struct iwl_mld_cooling_device` under `CONFIG_THERMAL`, plus prototypes for temp notifications, threshold config, and lifecycle.
- Integration role: thin boundary between core MLD object and thermal support.
- Study notes: only `iwl_mld_config_ctdp()` is thermal-framework-specific in the header.
