# Research: sources/bpf-next/drivers/acpi/acpica/utxferror.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utxferror.c`
Purpose: exported ACPICA error/warning/info print frontends with consistent prefixes and status decoding.

Important symbols/configuration: when `ACPI_NO_ERROR_MESSAGES` is not set, exports `acpi_error`, `acpi_exception`, `acpi_warning`, `acpi_info`, `acpi_bios_error`, `acpi_bios_exception`, and `acpi_bios_warning`. Output macros such as `ACPI_MSG_ERROR`, `ACPI_MSG_WARNING`, and redirect/suffix macros shape formatting.

Dependencies/integration: delegates actual emission to `acpi_os_printf` / `acpi_os_vprintf` and `acpi_format_exception`. Used throughout ACPICA for user-visible diagnostics.

Risks: no rate limiting or deduplication here; flooding control must happen at call sites or lower layers. When messages are compiled out with `ACPI_NO_ERROR_MESSAGES`, callers lose these diagnostics entirely.

Study notes: exception variants special-case `AE_OK` to avoid printing a bogus decoded error string.
