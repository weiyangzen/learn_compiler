# Research: sources/bpf-next/drivers/acpi/acpica/nsparse.c

Source group: `group-001025-d35f2e78bb87`
Grouped report: `Docs/researches/groups/group-001025-d35f2e78bb87_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nsparse.c`
- Purpose: namespace-facing AML parse/execute entry points for tables.
- Important symbols: `acpi_ns_execute_table`, `acpi_ns_one_complete_parse`, `acpi_ns_parse_table`.
- Dependencies: table lookup by index, owner-ID lookup, pseudo-method creation, walk-state creation/init, parser `acpi_ps_parse_aml`, table executor `acpi_ps_execute_table`.
- Integration role: translates a raw AML table into either executed module-level code or an explicit parser walk; currently `acpi_ns_parse_table` chooses table execution mode.
- Risks: module-level execution changes parse semantics to single-pass/in-place execution; pseudo-method object lifetime must be managed carefully; OSDT pass1 sets namespace override behavior.
- Study notes: `acpi_ns_execute_table` wraps a whole definition block as a temporary method with `ACPI_METHOD_MODULE_LEVEL`; `acpi_ns_one_complete_parse` remains as the general parser path but is not used by `acpi_ns_parse_table` here.
