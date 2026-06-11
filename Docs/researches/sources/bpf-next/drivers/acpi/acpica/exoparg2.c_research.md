# Research: sources/bpf-next/drivers/acpi/acpica/exoparg2.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exoparg2.c`
- Purpose: executes AML opcodes with 2 arguments for no-return (`Notify`), two-target return (`Divide`), one-target return (math/concat/index/conversion), and no-target return (logical ops, `Acquire`, `Wait`).
- Important symbols/config: `walk_state->op_info->flags` drives generic handling for `AML_MATH`, `AML_LOGICAL_NUMERIC`, and `AML_LOGICAL`; `AML_INDEX_OP` builds `ACPI_TYPE_LOCAL_REFERENCE` objects with `ACPI_REFCLASS_INDEX`.
- Dependencies/integration: bridges parser opcode metadata to execution helpers such as `acpi_ex_do_math_op`, `acpi_ut_divide`, `acpi_ex_do_concatenate`, `acpi_ex_concat_template`, `acpi_ev_queue_notify_request`, `acpi_ex_store`, and synchronization helpers.
- Risks/study notes: `Index` carefully distinguishes string/buffer/package indexing and returns bounds-specific AML errors; its reference object feeds later `DerefOf`/store logic in other files. `Divide` returns quotient in `result_obj` and stores remainder separately, so callers must respect ACPICA’s return-object convention rather than the AML argument order.
