# Research: sources/bpf-next/drivers/acpi/acpica/exfldio.c

Source group: `group-001023-765ece4f95e4`
Grouped report: `Docs/researches/groups/group-001023-765ece4f95e4_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exfldio.c`
- Purpose: low-level field datum I/O, region setup/validation, update-rule handling, and bit packing/unpacking for field accesses.
- Important symbols: `acpi_ex_setup_region()` validates region type/space/length and evaluates region arguments lazily; `acpi_ex_access_region()` computes region-relative byte offsets and invokes the installed address-space handler; `acpi_ex_field_datum_io()` demultiplexes buffer/region/bank/index fields and handles bank/index register programming; `acpi_ex_write_with_update_rule()` implements Preserve / WriteAsOnes / WriteAsZeros; `acpi_ex_extract_from_field()` and `acpi_ex_insert_into_field()` perform multi-datum bit slicing/merging.
- Dependencies: region evaluation, address-space dispatch, buffer-field evaluation, utility bit-mask macros, field metadata from objects created elsewhere.
- Integration role: core field-engine used by higher-level field reads/writes and indirectly by most AML operation-region accesses.
- Risks: code truncates `access_byte_width` to `sizeof(u64)` for the algorithm, so very wide accesses are chunked with care; region-limit validation has a permissive “interpreter slack” path; bit shifts explicitly guard against undefined C shift behavior.
- Study notes: if field semantics look wrong at runtime, this is the file to inspect first; it contains both hardware-region access and AML update-rule semantics.
