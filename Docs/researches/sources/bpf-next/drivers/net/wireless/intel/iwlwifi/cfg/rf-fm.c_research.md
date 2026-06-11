# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/rf-fm.c

Source group: `group-002800-d4a7ac558300`
Grouped report: `Docs/researches/groups/group-002800-d4a7ac558300_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/rf-fm.c`
- Purpose: RF capability table and firmware declarations for FM-family/BE-era radios.
- Important symbols/configuration: `IWL_DEVICE_FM` macro sets HT/VHT/UHB/EHT capability bits, antenna topology, RBDS count, NVM type/version; exports `iwl_rf_fm` and `iwl_rf_fm_160mhz`; declares multiple firmware prefixes with `IWL_CORE_FW()`.
- Dependencies/integration: depends only on `iwl-config.h`; it is the RF-side counterpart to MAC config files like `bz.c`/`sc.c`.
- Risks/study notes: the RF table is intentionally generic, with bandwidth-limited variant layered on top. Device-name strings for BE200/BE201/BE401-class products live here, so branding and RF personality are coupled in this file.
