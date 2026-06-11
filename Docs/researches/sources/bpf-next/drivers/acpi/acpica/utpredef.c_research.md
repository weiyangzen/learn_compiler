# Research: sources/bpf-next/drivers/acpi/acpica/utpredef.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utpredef.c`
Purpose: lookup and formatting support for predefined ACPI method/object metadata.

Important symbols/configuration: `ut_rtype_names[]`; lookup helpers `acpi_ut_get_next_predefined_method`, `acpi_ut_match_predefined_method`, `acpi_ut_get_expected_return_types`. Compiler/help-only additions include `acpi_ut_match_resource_name`, `acpi_ut_display_predefined_method`, `acpi_ut_get_resource_bit_width`, and static `acpi_ut_get_argument_types`.

Dependencies/integration: walks global predefined tables `acpi_gbl_predefined_methods` and `acpi_gbl_resource_names`, and interprets fields like `expected_btypes` and encoded `argument_list`. This supports predefined-name validation and tool-side introspection.

Risks: table walking depends on the package-return convention where a package-info entry immediately follows certain method entries; `acpi_ut_get_next_predefined_method` must stay aligned with table layout. Buffer formatting uses concatenation with caller-provided storage and assumes enough capacity.

Study notes: runtime-facing parts are mostly lookup/formatting helpers; much of the display logic is only compiled for iASL/acpi_help style tools.
