# Research: sources/bpf-next/drivers/acpi/acpica/utosi.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utosi.c`
Purpose: implements ACPICA’s `_OSI` interface database and the internal `_OSI` control-method behavior.

Important symbols/configuration: static `acpi_default_supported_interfaces[]` carries Windows/vendor strings and feature-group strings with flags like `ACPI_OSI_FEATURE`, `ACPI_OSI_OPTIONAL_FEATURE`, `ACPI_OSI_DEFAULT_INVALID`, and version values. APIs include `acpi_ut_initialize_interfaces`, `acpi_ut_interface_terminate`, `acpi_ut_install_interface`, `acpi_ut_remove_interface`, `acpi_ut_update_interfaces`, `acpi_ut_get_interface`, and `acpi_ut_osi_implementation`.

Dependencies/integration: protected by `acpi_gbl_osi_mutex`; interacts with globals `acpi_gbl_supported_interfaces`, `acpi_gbl_osi_data`, and optional `acpi_gbl_interface_handler`. External wrappers live in `utxface.c`.

Risks: the supported-interface list mixes static and dynamic nodes, so teardown/removal logic must preserve ownership rules. `_OSI` behavior materially affects AML execution paths, and `acpi_gbl_osi_data` tracks the newest Windows version requested, which may influence later policy outside this file.

Study notes: optional feature strings start invalid by default and must be enabled dynamically. `_OSI` returns `ACPI_UINT64_MAX` for true, matching ACPICA’s “Ones” semantics.
