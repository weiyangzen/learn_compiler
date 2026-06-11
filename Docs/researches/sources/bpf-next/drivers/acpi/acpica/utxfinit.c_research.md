# Research: sources/bpf-next/drivers/acpi/acpica/utxfinit.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utxfinit.c`
Purpose: exported ACPICA initialization sequencing for subsystem bring-up, hardware enablement, and device/object initialization.

Important symbols/configuration: `acpi_initialize_subsystem`, `acpi_enable_subsystem`, `acpi_initialize_objects`, each exported with `ACPI_EXPORT_SYMBOL_INIT`. Flags like `ACPI_NO_FACS_INIT`, `ACPI_NO_ACPI_ENABLE`, `ACPI_NO_EVENT_INIT`, `ACPI_NO_HANDLER_INIT`, `ACPI_NO_DEVICE_INIT`, and `ACPI_NO_ADDRESS_SPACE_INIT` gate stages.

Dependencies/integration: orchestrates OSL init, global init, mutex init, namespace root init, `_OSI` init, FACS mapping, ACPI mode switch, event init, SCI/global-lock handler install, namespace device init, and cache purging. Pulls in `acevents.h`, `acnamesp.h`, `actables.h`, and debug support.

Risks: initialization is multi-stage and stateful; a failure leaves earlier stages initialized, so higher layers need matching shutdown/error recovery discipline. Reduced-hardware builds compile out major enablement steps.

Study notes: `acpi_gbl_early_initialization` flips in `acpi_enable_subsystem`, and `ACPI_INITIALIZED_OK` is only set after `acpi_initialize_objects`.
