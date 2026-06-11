# Research: sources/bpf-next/include/linux/prmt.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/prmt.h`
Purpose: tiny ACPI PRMT interface wrapper. It exposes `init_prmt()`, `acpi_prm_handler_available()`, and `acpi_call_prm_handler()` when `CONFIG_ACPI_PRMT` is enabled, otherwise stubs return `false` or `-EOPNOTSUPP`. Integration depends on `guid_t` from `<linux/uuid.h>`; study note is that consumers must handle unsupported configurations explicitly.
