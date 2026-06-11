# Research: sources/bpf-next/drivers/acpi/acpica/exresolv.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exresolv.c`
- Purpose: central “resolve to value” layer for stack operands, handling both operand descriptors and namespace nodes, plus a multi-resolution helper for `ObjectType`/`SizeOf`-style queries.
- Important symbols/config: `acpi_ex_resolve_to_value` first resolves operand objects then named nodes; static `acpi_ex_resolve_object_to_value` handles locals/args, index refs, `RefOf`, fields, packages, and buffers; `acpi_ex_resolve_multiple` walks nested references to derive a base type/object.
- Dependencies/integration: this is on the hot path before most opcode execution and coordinates with method data access, namespace attachment, field reads, and package/buffer evaluation.
- Risks/study notes: behavior depends on current opcode in a few places, notably package `Index` dereference suppression for method call and `CopyObject`. `acpi_ex_resolve_multiple` detects circular self-reference only in a narrow case (`obj_desc == operand`), so broader cycles would need external guarantees.
