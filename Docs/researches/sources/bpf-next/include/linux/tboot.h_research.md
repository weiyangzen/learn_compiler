# Research: sources/bpf-next/include/linux/tboot.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/tboot.h`
- Purpose: shared ABI between kernel and Intel TXT `tboot`, including shutdown commands and shared-memory layout.
- Important symbols: shutdown enum values `TB_SHUTDOWN_*`; packed structs `tboot_mac_region`, `tboot_acpi_generic_address`, `tboot_acpi_sleep_info`, `tboot`; UUID macro `TBOOT_UUID`; helpers `tboot_enabled()`, `tboot_probe()`, `tboot_shutdown()`, `tboot_get_dmar_table()`.
- Configuration/dependencies: gated by `CONFIG_INTEL_TXT`; pulls in ACPI types and exposes packed, versioned binary layouts.
- Integration role: kernel TXT/runtime code reads and populates the shared page for suspend/shutdown/MAC-region handling and optional DMAR table substitution.
- Risks/study notes: struct comments document versioned field growth, so layout stability matters; all fields are packed and some are physical addresses, making alignment and width assumptions ABI-sensitive; disabled builds reduce everything to macros/no-ops.
