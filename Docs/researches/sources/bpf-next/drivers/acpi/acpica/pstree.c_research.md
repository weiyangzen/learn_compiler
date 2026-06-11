# Research: sources/bpf-next/drivers/acpi/acpica/pstree.c

Source group: `group-001026-4b39f553a345`
Grouped report: `Docs/researches/groups/group-001026-4b39f553a345_research.md`

## `sources/bpf-next/drivers/acpi/acpica/pstree.c`
- Purpose: parse-tree utilities for argument access, argument append, and depth-first traversal.
- Important symbols: `acpi_ps_get_arg()`, `acpi_ps_append_arg()`, `acpi_ps_get_depth_next()`. Optional obsolete helper `acpi_ps_get_child()` is compile-guarded out unless enabled.
- Dependencies/integration: depends on opcode metadata to decide whether an opcode legally has argument subobjects. Parse creation and deletion paths use `append_arg`, while tree walkers/disassemblers use `get_depth_next`.
- Risks: `acpi_ps_append_arg()` increments `arg_list_length` while walking the appended chain, so reusing an already-linked list would distort counts and parents. `get_depth_next()` stops when it encounters `origin` in parent argument chains, so callers must supply a correct subtree root.
- Study notes: ACPICA models child lists as singly linked `value.arg` + `next` chains, not arrays; most parser tree operations in adjacent files depend on that representation.
