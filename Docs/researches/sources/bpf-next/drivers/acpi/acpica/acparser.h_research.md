# Research: sources/bpf-next/drivers/acpi/acpica/acparser.h

Source group: `group-001019-03bffc4238d0`
Grouped report: `Docs/researches/groups/group-001019-03bffc4238d0_research.md`

## `sources/bpf-next/drivers/acpi/acpica/acparser.h`
- Purpose: parser subsystem interface for AML parsing, parse tree creation/walking, scope management, and opcode/name extraction.
- Important symbols/config: parse-mode flags (`ACPI_PARSE_*`), exposed opcode index tables, and `acpi_ps_*` APIs grouped by module (`psxface`, `psargs`, `psfind`, `psobject`, `psopinfo`, `psparse`, `psloop`, `psscope`, `pstree`, `pswalk`, `psutils`, `psdump`).
- Dependencies: evaluate info, parse state, walk state, parse objects, namespace nodes, operand objects, owner IDs.
- Integration role: converts AML byte streams into parse objects and drives callback-based walks used by namespace loading and method execution.
- Risks: parser behavior changes with flags such as load pass 1/2, execute, disassemble, deferred op, and module-level parsing; tree deletion ownership must match caller expectations.
- Study notes: start with `acpi_ps_parse_aml()`, then scope helpers, then tree walkers; the header shows the parser’s full lifecycle from raw AML bytes to walked parse trees.
