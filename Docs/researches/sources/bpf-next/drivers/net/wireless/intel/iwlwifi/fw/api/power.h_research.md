# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/power.h

Source group: `group-002805-13f50682cd15`
Grouped report: `Docs/researches/groups/group-002805-13f50682cd15_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/power.h`
Large power-management ABI header spanning LTR, legacy/mac/device power tables, TX power restriction commands, SAR/PPAG/geographic power tables, beacon filtering, and 6 GHz AP transmit constraints.

- Purpose: centralizes host-to-firmware power and RF constraint programming, from client PM behavior to per-chain SAR limits and regulatory backoff tables.
- Important symbols: `iwl_ltr_config_cmd_v1` and current `iwl_ltr_config_cmd`, `iwl_powertable_cmd`, `iwl_device_power_cmd`, `iwl_mac_power_cmd`, TX power reduction command families (`iwl_dev_tx_power_cmd_v3_v8`, current `iwl_dev_tx_power_cmd`), geo power profile variants, `iwl_ppag_table_cmd`, `iwl_beacon_filter_cmd`, and `iwl_txpower_constraints_cmd`.
- Configuration model: many feature enums/flags drive selective behavior: `iwl_ltr_config_flags`, `iwl_power_flags`, `iwl_device_power_flags`, `iwl_dev_tx_power_cmd_mode`, geo-table operations, and `iwl_ppag_flags`. Numerous size macros define band/chain/profile matrix dimensions that change by version.
- Dependencies: includes `nvm-reg.h` for BIOS config headers/values reused by geo-power and PPAG/TAS-era commands. This ties RF power policy to the same BIOS-originated metadata model used in regulatory commands.
- Integration role: powers both generic PM state transitions and RF transmit-power governance. Driver code will pick specific struct versions based on firmware API version, often combining per-link/device restrictions with BIOS/regulatory-derived tables.
- Risks/study notes: highest complexity here is version matrix churn. Arrays change dimensionality across versions, and command meaning changes with `set_mode`; the same union carries materially different layouts. Endianness consistency is mostly strict, but some embedded signed power arrays use `__s8`; callers must not apply little-endian conversion there. Macro initializers like `IWL_BF_CMD_CONFIG` are also part of the ABI usage surface.
