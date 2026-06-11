# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/img.c

Source group: `group-002807-25a6eda25fd6`
Grouped report: `Docs/researches/groups/group-002807-25a6eda25fd6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/img.c`
- Purpose: small metadata lookup module for firmware command versions, BIOS revision support, notification versions, and assert-code descriptions.
- Important symbols/configuration: `iwl_fw_lookup_cmd_bios_supported_revision()`, `iwl_fw_lookup_cmd_ver()`, `iwl_fw_lookup_notif_ver()`, static `advanced_lookup[]`, and `iwl_fw_lookup_assert_desc()`.
- Dependencies/integration: all lookups consume `fw->ucode_capa.cmd_versions` / `cmd_bios_tables` populated from firmware TLVs; many other files in this subset use these helpers for versioned parsing or feature selection.
- Risks: lookups are linear scans over firmware-provided tables; defaults are important because “unknown” command/notif versions explicitly fall back to caller-supplied values.
- Study notes: the assert description table only matches on `num & ~FW_SYSASSERT_CPU_MASK`; unmatched codes intentionally collapse to `"ADVANCED_SYSASSERT"`.
