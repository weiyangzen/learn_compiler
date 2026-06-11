# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-config.h

Source group: `group-002808-583f02a2503c`
Grouped report: `Docs/researches/groups/group-002808-583f02a2503c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-config.h`
- Defines device taxonomy and configuration schema: device families, LED/NVM enums, antenna masks, API/core translation helpers, HT/thermal/EEPROM/base-parameter structures, MAC config, RF config, device matching info, and a long set of external config/name declarations for supported parts.
- This is the primary compile-time hardware-description contract consumed by transport, firmware selection, and opmode startup. Risks/study points: config is split between family-level (`iwl_family_base_params`), MAC-level (`iwl_mac_cfg`), and RF-level (`iwl_rf_cfg`) data; firmware API compatibility can come from either MAC or RF ranges; many behavior flags are packed bitfields, so reading call sites matters for semantics.
