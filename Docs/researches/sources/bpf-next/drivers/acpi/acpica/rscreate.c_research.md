# Research: sources/bpf-next/drivers/acpi/acpica/rscreate.c

Source group: `group-001027-6375e2bfe359`
Grouped report: `Docs/researches/groups/group-001027-6375e2bfe359_research.md`

## `sources/bpf-next/drivers/acpi/acpica/rscreate.c`
Purpose: allocates and builds concrete resource outputs: internal resource lists from AML buffers, PCI routing tables from package objects, and AML buffers from internal resource lists.

Important symbols/configuration:
- `acpi_buffer_to_resource`: convenience AML-buffer to newly allocated resource list.
- `acpi_rs_create_resource_list`: fills caller buffer with parsed resources from `_CRS/_PRS`-style AML.
- `acpi_rs_create_pci_routing_table`: materializes `_PRT` package data into `struct acpi_pci_routing_table` entries.
- `acpi_rs_create_aml_resources`: serializes a resource list for `_SRS`.

Dependencies:
- Uses length calculators from `rscalc.c`.
- Uses walkers/converters from `rslist.c`.
- Uses namespace pathname expansion via `acpi_ns_handle_to_pathname`.
- Buffer management via `acpi_ut_initialize_buffer`.

Integration role:
- This is the construction layer used by public API wrappers in `rsutils.c`/`rsxface.c`.

Risks:
- `_PRT` conversion is strict about object types and package size; malformed firmware data returns hard errors.
- Buffer advancement in `_PRT` creation depends on previously written `user_prt->length`, so corruption there would cascade.
- `acpi_buffer_to_resource` tolerates missing end-tag, while other paths may require it; callers need to know the contract difference.

Study notes:
- `_PRT` handling supports source as reference, string, or integer-null sentinel; that flexibility matters when reading firmware quirks.
- AML/resource conversion is always two-phase: size calculation, then actual walk/transform.
