# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/system.h

Source group: `group-002806-3177545d8fc6`
Grouped report: `Docs/researches/groups/group-002806-3177545d8fc6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/system.h`
- Purpose: small system-control ABI for SoC latency/power-stabilization configuration and feature disablement.
- Important symbols/config: `SOC_CONFIG_CMD_FLAGS_*`, `SOC_FLAGS_LTR_APPLY_DELAY_*`, `struct iwl_soc_configuration_cmd`, and `struct iwl_system_features_control_cmd`.
- Dependencies/integration: depends only on standard endian types and `BIT()`; likely used during bring-up/power configuration before higher-level MAC operations.
- Risks: `iwl_soc_configuration_cmd.flags` has version-dependent semantics called out in the comment: v1 treats the value as an integer, v2 as independent bits; `features[4]` is just a raw bitmap with no in-file enum, so meaning lives elsewhere.
- Study notes: this header is structurally simple but semantically sensitive because it affects platform behavior rather than packet processing; the version note on `flags` is the main compatibility point to remember.
