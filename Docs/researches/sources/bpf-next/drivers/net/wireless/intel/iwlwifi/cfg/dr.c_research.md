# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/dr.c

Source group: `group-002800-d4a7ac558300`
Grouped report: `Docs/researches/groups/group-002800-d4a7ac558300_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/dr.c`
- Purpose: MAC configuration for DR-family devices.
- Important symbols/configuration: same core-release encoding style as BZ/SC, `iwl_dr_base` mirrors EHT-era transport/debug settings, `iwl_dr_mac_cfg` defines integrated gen2 behavior, and `IWL_CORE_FW()` declares the firmware image family.
- Dependencies/integration: depends on `iwl-prph.h`, `fw/api/txq.h`, and `iwl-config.h`; likely paired with separate RF config tables elsewhere.
- Risks/study notes: very similar to `bz.c`/`sc.c`, so the meaningful differences are the device-family ID and firmware prefix. This suggests a strong pattern of “shared transport base + family-specific identity”.
