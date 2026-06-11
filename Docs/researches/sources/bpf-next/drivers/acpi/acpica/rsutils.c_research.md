# Research: sources/bpf-next/drivers/acpi/acpica/rsutils.c

Source group: `group-001027-6375e2bfe359`
Grouped report: `Docs/researches/groups/group-001027-6375e2bfe359_research.md`

## `sources/bpf-next/drivers/acpi/acpica/rsutils.c`
Purpose: low-level utilities for bitmask conversion, safe field movement, resource-source handling, and method-level resource retrieval/set operations.

Important symbols/configuration:
- Bitmask helpers: `acpi_rs_decode_bitmask`, `acpi_rs_encode_bitmask`.
- Copy/length helpers: `acpi_rs_move_data`, `acpi_rs_set_resource_length`, `acpi_rs_set_resource_header`.
- Optional-string helpers: `acpi_rs_get_resource_source`, `acpi_rs_set_resource_source`.
- Method wrappers: `acpi_rs_get_{prt,crs,prs,aei}_method_data`, `acpi_rs_get_method_data`, `acpi_rs_set_srs_method_data`.

Dependencies:
- Calls into namespace/interpreter utilities such as `acpi_ut_evaluate_object`, `acpi_ns_evaluate`, reference management, and buffer/object allocation.
- Uses constructors in `rscreate.c`.

Integration role:
- Provides both data-plane helpers used by converters and control-plane helpers used by public resource APIs.

Risks:
- `acpi_rs_set_resource_source` bases presence on `string_length`, but also copies with `strcpy`; caller invariants around stored length and null-termination matter.
- `acpi_rs_move_data` treats 8-bit and string/blob cases as raw `memcpy`, while wider moves use endian/misalignment-safe macros.
- `_SRS` path allocates an AML buffer and wraps it in a temporary internal object; failure paths must preserve ownership, which is handled but subtle.

Study notes:
- `acpi_rs_get_resource_source` rounds copied string storage to native word size because internal resource entries must stay aligned.
- Method wrappers always evaluate firmware objects first, then translate their returned buffers/packages into ACPICA’s public resource structures.
