# Research: sources/bpf-next/include/linux/efi-bgrt.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/efi-bgrt.h`
ACPI BGRT support header exposing initialization/parsing hooks and, when enabled, the exported BGRT table/image state. Dependencies are ACPI types and `CONFIG_ACPI_BGRT`; integration role is firmware-logo/table parsing during EFI/ACPI init. Risk/study note: under `!CONFIG_ACPI_BGRT` everything becomes a stub, and the comment explicitly says the exported BGRT data is only valid if the image pointer/state was populated elsewhere.
