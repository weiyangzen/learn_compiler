# Research: sources/bpf-next/drivers/acpi/acpica/pswalk.c

Source group: `group-001026-4b39f553a345`
Grouped report: `Docs/researches/groups/group-001026-4b39f553a345_research.md`

## `sources/bpf-next/drivers/acpi/acpica/pswalk.c`
- Purpose: parse-tree destruction walker.
- Important symbols: `acpi_ps_delete_parse_tree()`.
- Dependencies/integration: walks children via `acpi_ps_get_arg()` and frees nodes via `acpi_ps_free_op()`. Debug builds can print opcode names and selected literal/namepath values during deletion.
- Risks: deletion is iterative and uses `parent` tracking to distinguish descent from ascent; correctness depends on well-formed parent/next links. If tree structure is already corrupted, this walker could mis-traverse.
- Study notes: this is the parse-tree analogue of namespace walkers: explicit iterative depth-first traversal, chosen to avoid recursion.
