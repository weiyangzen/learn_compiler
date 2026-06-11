# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/bz.c

Source group: `group-002800-d4a7ac558300`
Grouped report: `Docs/researches/groups/group-002800-d4a7ac558300_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/cfg/bz.c`
- Purpose: MAC configuration for BZ-family devices.
- Important symbols/configuration: firmware “core” max 102 encoded as API, API minimum 100, `iwl_bz_base` with EHT-era queue sizing and monitor register descriptions including DBGI SRAM FIFO pointers, and exported `iwl_bz_mac_cfg` / `iwl_gl_mac_cfg`.
- Dependencies/integration: depends on `iwl-prph.h` and `fw/api/txq.h`; `EXPORT_SYMBOL_IF_IWLWIFI_KUNIT(iwl_bz_mac_cfg)` shows test visibility is intentional.
- Risks/study notes: this file uses core-release encoding rather than simple API integers, which is a newer firmware-versioning scheme. Differences between `iwl_bz_mac_cfg` and `iwl_gl_mac_cfg` are mostly integrated/clock-latency choices.
