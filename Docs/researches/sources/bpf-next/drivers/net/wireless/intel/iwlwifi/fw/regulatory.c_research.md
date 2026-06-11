# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/regulatory.c

Source group: `group-002807-25a6eda25fd6`
Grouped report: `Docs/researches/groups/group-002807-25a6eda25fd6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/regulatory.c`
- Purpose: BIOS/UEFI-backed regulatory helper layer for SAR, geographic SAR, PPAG, TAS, DSM-derived settings, and related policy gating.
- Important symbols/configuration: BIOS loader macros (`GET_BIOS_TABLE`, `IWL_BIOS_TABLE_LOADER*`), approved DMI allowlists for PPAG/TAS, SAR helpers (`iwl_sar_geo_support()`, `iwl_sar_geo_fill_table()`, `iwl_sar_fill_profile()`), PPAG/TAS predicates, TAS selection parser, MCC block-list helper, DSM wrapper `iwl_bios_get_dsm()`, and puncturing/RFI predicates.
- Dependencies/integration: bridges runtime state with ACPI/UEFI table readers, firmware version/capability info (`fwrt->fw->ucode_ver`), DMI system identification, and per-platform regulatory data stored in `iwl_fw_runtime`.
- Risks: many decisions are policy-encoded in DMI tables and firmware-version heuristics rather than capability bits; `GET_BIOS_TABLE` prefers UEFI only when `uefi_tables_lock_status` allows it, then falls back to ACPI, so behavior can vary by platform state.
- Study notes: `iwl_sar_geo_support()` is a notable compatibility heuristic based on firmware serial versions because no explicit capability flag exists in the visible code.
