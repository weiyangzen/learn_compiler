# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/devices.c

Source group: `group-002802-4dde6172ced6`
Grouped report: `Docs/researches/groups/group-002802-4dde6172ced6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/devices.c`

Purpose: device-family specific configuration table and helper logic for DVM-era Intel wireless chipsets (1000/2000/5000/6000 families).

Important symbols/configuration:
- Thermal threshold helpers per family: `iwl1000_set_ct_threshold`, `iwl2000_set_ct_threshold`, `iwl5150_set_ct_threshold`, `iwl6000_set_ct_threshold`.
- NIC config hooks: `iwl1000_nic_config`, `iwl2000_nic_config`, `iwl6000_nic_config`; they program family-specific CSR/PRPH bits.
- Beacon-time math for channel switching: `iwl_beacon_time_mask_low/high`, `iwl_usecs_to_beacons`, `iwl_add_beacon_time`.
- Family sensitivity tables: `iwl1000_sensitivity`, `iwl2000_sensitivity`, `iwl5000_sensitivity`, `iwl5150_sensitivity`, `iwl6000_sensitivity`.
- 5150-specific temp calibration: `iwl_temp_calib_to_offset`, `iwl5150_temperature`.
- Channel switch implementations: `iwl5000_hw_channel_switch`, `iwl6000_hw_channel_switch`.
- Exported per-family configs: `iwl_dvm_*_cfg` objects populate `struct iwl_dvm_cfg`.

Dependencies:
- Depends on `dev.h` data model, firmware command IDs/structs from `commands.h`, and transport register helpers from `iwl-io.h`/`iwl-prph.h`.
- Uses NVM calibration fields (`priv->nvm_data`) and mac80211 CSA input (`ieee80211_channel_switch`).

Integration role:
- `main.c` selects one `iwl_dvm_cfg` by `device_family`, and the rest of the driver uses the resulting hook table for HW params, channel switching, temperature reporting, BT support, and power/thermal quirks.
- Sensitivity table pointers are stored into `priv->hw_params.sens` and consumed by calibration code elsewhere.

Risks:
- Channel switch timing logic is duplicated across 5000/6000 variants and depends on subtle TSF/beacon arithmetic.
- `iwl_beacon_time_mask_low/high` use `(1 << tsf_bits)` on `u32`; safe for the current constant `22`, but brittle if reused differently.
- Family behavior is scattered across many config bits; missing one in a new family mapping would silently degrade features.

Study notes:
- Treat `iwl_dvm_cfg` as the per-chip capability descriptor.
- Compare 5000 vs 6000 channel switch code to spot only allocation/command-struct differences, not algorithmic changes.
