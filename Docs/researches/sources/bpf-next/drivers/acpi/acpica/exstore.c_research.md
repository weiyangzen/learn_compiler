# Research: sources/bpf-next/drivers/acpi/acpica/exstore.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exstore.c`
- Purpose: top-level store dispatcher for AML `Store`-like behavior into namespace nodes, references, package elements, buffers/strings via index refs, locals/args, and `Debug`.
- Important symbols/config: `acpi_ex_store` accepts either named descriptors or reference objects; `acpi_ex_store_object_to_index` treats package writes as object replacement/copy and string/buffer index writes as single-byte stores.
- Dependencies/integration: sits between opcode handlers and lower-level node/object store helpers (`acpi_ex_store_object_to_node`, `acpi_ds_store_object_to_local`, `acpi_ut_copy_iobject_to_iobject`).
- Risks/study notes: package element replacement manually adjusts reference counts based on parent package reference count, which is subtle and easy to break. Byte-wise index writes intentionally collapse all source types to the first byte/LSB.
