# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/sc.c

Source group: `group-002800-d4a7ac558300`
Grouped report: `Docs/researches/groups/group-002800-d4a7ac558300_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/sc.c`
- Purpose: MAC configuration for SC-family devices.
- Important symbols/configuration: core-release max 102/API min 100, `iwl_sc_base` with EHT-era queue/debug settings, `iwl_sc_mac_cfg` for integrated gen2 devices, and firmware-family declarations via `IWL_CORE_FW()` for FM/WH/SC2 variants.
- Dependencies/integration: same transport/debug dependency pattern as `bz.c` and `dr.c`; intended to combine with RF configs from `rf-fm.c`, `rf-wh.c`, or related files.
- Risks/study notes: structurally very close to `dr.c`/`bz.c`, which suggests the main role is family identification and firmware-prefix mapping. The presence of both `sc` and `sc2` firmware prefixes implies sub-revisions within the same MAC family.
