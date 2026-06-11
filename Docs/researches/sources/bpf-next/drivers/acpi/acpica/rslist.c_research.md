# Research: sources/bpf-next/drivers/acpi/acpica/rslist.c

Source group: `group-001027-6375e2bfe359`
Grouped report: `Docs/researches/groups/group-001027-6375e2bfe359_research.md`

## `sources/bpf-next/drivers/acpi/acpica/rslist.c`
Purpose: list walkers that bridge between raw AML resource streams and internal linked resource lists.

Important symbols/configuration:
- `acpi_rs_convert_aml_to_resources`: callback for AML walking, selecting the proper get-conversion table per descriptor.
- `acpi_rs_convert_resources_to_aml`: walks internal list and emits AML descriptors.

Dependencies:
- Dispatch/size metadata from `rsinfo.c`.
- Core conversion routines from `rsmisc.c`.
- AML validation helpers from ACPICA utilities.

Integration role:
- This is the operational glue layer between walkers and table-driven converters. `rscreate.c` uses it for actual transformations after sizing.

Risks:
- Unsupported/invalid serial-bus subtype yields `NULL` dispatch and fails conversion.
- Internal list walking trusts `resource->length`; zero-length resource is explicitly fatal to avoid infinite loops.
- AML emission stops only at `END_TAG`; malformed internal lists missing it return `AE_AML_NO_RESOURCE_END_TAG`.

Study notes:
- The callback model lets ACPICA reuse a generic AML descriptor walker while centralizing per-descriptor translation here.
- Misalignment is warned about on AML->resource output because internal structs must be word-aligned on some architectures.
