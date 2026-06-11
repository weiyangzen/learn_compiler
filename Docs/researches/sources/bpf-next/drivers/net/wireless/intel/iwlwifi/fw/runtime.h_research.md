# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/runtime.h

Source group: `group-002808-583f02a2503c`
Grouped report: `Docs/researches/groups/group-002808-583f02a2503c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/runtime.h`
- Defines `struct iwl_fw_runtime`, the central mutable state for loaded firmware: transport/fw pointers, paging DB, shared-memory config, dump worker state, SAR/GEO/PPAG/SGOM/UATS/DSM regulatory caches, PHY filters, timestamping, and optional debugfs/TPC fields. Also defines runtime ops hooks and the shared-memory config structs.
- This header is the integration nexus between transport, debug, paging, BIOS/UEFI regulatory loading, and firmware command execution. Risks/study points: many fields are conditionally compiled (`CONFIG_IWLWIFI_DEBUGFS`, `CONFIG_ACPI`, `CONFIG_EFI`), `iwl_fw_runtime_free()` must cancel all delayed work and free D3 debug state, and regulatory arrays are fixed-size caches sized by constants from `fw/regulatory.h`.
