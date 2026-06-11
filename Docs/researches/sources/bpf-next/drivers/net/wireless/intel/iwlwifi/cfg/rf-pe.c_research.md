# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/rf-pe.c

Source group: `group-002800-d4a7ac558300`
Grouped report: `Docs/researches/groups/group-002800-d4a7ac558300_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/rf-pe.c`
- Purpose: placeholder branding-only file for PE-family naming.
- Important symbols/configuration: only exports user-facing adapter name strings (`BN201`, `BN203`, `BE223`, plus Killer-branded names).
- Dependencies/integration: includes `iwl-config.h` but defines no RF config object or firmware macro; comment says current `iwl_rf_wh/iwl_rf_wh_160mhz` are aliases for FM ones.
- Risks/study notes: this file is intentionally minimal; it mainly documents naming/productization status rather than behavior. Any actual RF capability for these names must come from other config objects.
