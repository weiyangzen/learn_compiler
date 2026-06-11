# Research: sources/bpf-next/drivers/acpi/acpica/utmisc.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utmisc.c`
Purpose: grab-bag ACPICA utilities for ID checks, endian conversion, integer width setup, state creation helpers, package walking, and debug pathname printing.

Important symbols/configuration: `acpi_ut_is_pci_root_bridge`, conditional `acpi_ut_is_aml_table`, `acpi_ut_dword_byte_swap`, `acpi_ut_set_integer_width`, `acpi_ut_create_update_state_and_push`, `acpi_ut_walk_package_tree`, and debug-only `acpi_ut_display_init_pathname`. `acpi_ut_set_integer_width` updates globals `acpi_gbl_integer_bit_width`, `acpi_gbl_integer_nybble_width`, and `acpi_gbl_integer_byte_width`.

Dependencies/integration: uses namespace helpers (`acpi_ns_handle_to_pathname`), generic-state stack helpers, and package object layout. `acpi_ut_walk_package_tree` is an internal traversal primitive used by package sizing/conversion logic in `utobject.c`.

Risks: package walker uses manual stack/state management and mixed object/node handling; callback behavior must tolerate null package elements and namespace nodes. Several paths early-return on callback error without locally freeing all transient state, so callers depend on stack discipline and callback correctness.

Study notes: AML-table recognition is compile-target dependent. The package walker distinguishes `ACPI_COPY_TYPE_SIMPLE` vs `ACPI_COPY_TYPE_PACKAGE`, which is the main protocol to understand before following package serialization code.
