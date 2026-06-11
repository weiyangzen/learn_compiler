# Research: sources/bpf-next/drivers/acpi/acpica/utresrc.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utresrc.c`
Purpose: validates and walks raw AML resource templates, and provides descriptor length/type helpers.

Important symbols/configuration: global descriptor-size tables `acpi_gbl_resource_aml_sizes[]` and `acpi_gbl_resource_aml_serial_bus_sizes[]`; local type policy table `acpi_gbl_resource_types[]`; core APIs `acpi_ut_walk_aml_resources`, `acpi_ut_validate_resource`, `acpi_ut_get_resource_type`, `acpi_ut_get_resource_length`, `acpi_ut_get_resource_header_length`, `acpi_ut_get_descriptor_length`, `acpi_ut_get_resource_end_tag`.

Dependencies/integration: relies on AML resource layout structs/macros from `acresrc.h`, callback type `acpi_walk_aml_callback`, and ACPICA error reporting. Resource-template consumers can either walk all descriptors or directly locate the end tag.

Risks: validation is table-driven and sensitive to spec updates. `acpi_ut_walk_aml_resources` can synthesize an end-tag callback on malformed buffers, which is helpful for length computation but means callers must distinguish successful completion from `AE_AML_NO_RESOURCE_END_TAG`.

Study notes: serial-bus descriptors get extra validation of `common_serial_bus.type`. This file is the main gatekeeper preventing bogus resource lengths/types from propagating deeper.
