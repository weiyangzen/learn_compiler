# Research: sources/bpf-next/drivers/acpi/acpica/rscalc.c

Source group: `group-001027-6375e2bfe359`
Grouped report: `Docs/researches/groups/group-001027-6375e2bfe359_research.md`

## `sources/bpf-next/drivers/acpi/acpica/rscalc.c`
Purpose: computes required buffer sizes for converting between AML resource streams, internal `struct acpi_resource` lists, and PCI routing table outputs.

Important symbols/configuration:
- `acpi_rs_get_aml_length`: sizes AML output from an internal resource list.
- `acpi_rs_get_list_length`: sizes internal resource-list storage from an AML byte stream.
- `acpi_rs_get_pci_routing_table_length`: sizes `_PRT` output structures.
- Helpers: `acpi_rs_count_set_bits`, `acpi_rs_struct_option_length`, `acpi_rs_stream_option_length`.

Dependencies:
- Uses size/dispatch metadata from `rsinfo.c` globals such as `acpi_gbl_aml_resource_sizes`, `acpi_gbl_resource_struct_sizes`, serial-bus size tables.
- Uses AML validators/parsers like `acpi_ut_validate_resource`, `acpi_ut_get_resource_length`, `acpi_ut_get_descriptor_length`.
- Uses namespace pathname sizing via `acpi_ns_get_pathname_length`.

Integration role:
- Preflight allocator for `rscreate.c` and resource walking paths. Prevents under-allocation before actual conversion.

Risks:
- Logic is resource-type specific and long; adding a new descriptor requires updates here or size calculations drift from converters.
- Several calculations depend on offsets/lengths embedded in AML payloads; malformed but superficially valid descriptors could stress these paths.
- Serial-bus sizing assumes subtype indexes are valid once parsed.

Study notes:
- Alignment is a first-class concern: internal descriptor sizes are rounded to native word size, `_PRT` entries to 64-bit alignment.
- Optional trailing strings/vendor blobs are accounted for differently depending on whether conversion direction is stream->list or list->stream.
