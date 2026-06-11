# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/regulatory.h

Source group: `group-002808-583f02a2503c`
Grouped report: `Docs/researches/groups/group-002808-583f02a2503c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/regulatory.h`
- Declares the firmware-runtime regulatory data model and BIOS/UEFI-facing helpers: SAR (`iwl_sar_profile`, `iwl_sar_profile_chain`), GEO (`iwl_geo_profile`, `iwl_geo_profile_band`), PPAG (`iwl_ppag_chain`), TAS (`iwl_tas_data`, `iwl_tas_selection_data`), DSM enums/bitmaps, and DSBR/PHY-filter helpers. Key constants define profile counts, chain counts, subband counts, approval masks, and value bounds.
- Integrates directly with `struct iwl_fw_runtime` and `struct iwl_trans`; consumers fill runtime caches via `iwl_bios_get_*()` and later derive FW tables with `iwl_sar_fill_profile()` / `iwl_sar_geo_fill_table()`. Risks/study points: revision-dependent table layouts are normalized into “max revision” in-memory forms, `iwl_bios_get_ppag_flags()` changes behavior at BIOS rev 4, and `iwl_bios_setup_step()` silently gates DSBR handling to integrated `>= BZ` devices.
