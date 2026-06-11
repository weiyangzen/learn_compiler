# Research: sources/bpf-next/drivers/acpi/acpica/hwacpi.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/hwacpi.c`
- Purpose: hardware-mode transition helpers between legacy and ACPI mode for non-reduced-hardware platforms.
- Important symbols/config: compiled out under `ACPI_REDUCED_HARDWARE`; `acpi_hw_set_mode` uses FADT `smi_command`, `acpi_enable`, `acpi_disable`; `acpi_hw_get_mode` reads `ACPI_BITREG_SCI_ENABLE`.
- Dependencies/integration: belongs to the hardware layer and uses FADT globals plus low-level register/port I/O helpers.
- Risks/study notes: unsupported transitions are not always hard errors: if both enable/disable are zero, set-mode returns `AE_OK` after logging. Reduced-hardware systems are treated as permanently ACPI mode.
