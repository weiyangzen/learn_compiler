# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/nvm-reg.h

Source group: `group-002805-13f50682cd15`
Grouped report: `Docs/researches/groups/group-002805-13f50682cd15_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/nvm-reg.h`
Firmware ABI for NVM access and regulatory management: reading NVM sections, obtaining SKU/regulatory info, MCC updates, TAS, LARI BIOS overrides, PNVM completion, and MCC-to-AP-type tables.

- Purpose: groups regulatory/NVM subcommands and wire structs for persistent config/regulatory state exchange with firmware.
- Important symbols: `iwl_nvm_access_cmd`/`resp`, `iwl_nvm_get_info_rsp_v3` and current `iwl_nvm_get_info_rsp`, `iwl_mcc_update_cmd`, MCC response variants `iwl_mcc_update_resp_v3/v4/v8`, TAS config variants (`iwl_tas_config_cmd_common`, `_v3`, `_v4`, current), LARI config change variants (`_v1`, `_v6`, `_v8`, current), and `iwl_mcc_allowed_ap_type_cmd`.
- Configuration model: enums encode NVM operation/target/section, SKU feature bits, geo info, MCC source/status, TAS UHB permissions, and LARI config masks. BIOS-derived policy is modeled with `iwl_bios_config_hdr` and `bios_value_u32`.
- Dependencies: standalone aside from Linux integer types; imported by `power.h` for BIOS config structs and likely by regulatory code to decode MCC/LAR/TAS state.
- Integration role: this header bridges immutable or semi-static platform data into firmware behavior: NVM sections, country code switching, platform antenna restrictions, and BIOS-originated policy overrides for 6 GHz/11ax/11be/11bn/U-NII features.
- Risks/study notes: command/response version skew is substantial and easy to mishandle because fields widen over time (`cap` grows, channel arrays grow, LARI payloads add bitmaps and BIOS header). Flexible-array responses depend on `n_channels`; driver must bounds-check against version-specific channel counts and not assume `IWL_NUM_CHANNELS_V1`/`V2` interchangeability.
