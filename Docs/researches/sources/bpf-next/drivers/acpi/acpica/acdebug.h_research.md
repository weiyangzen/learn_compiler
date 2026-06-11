# Research: sources/bpf-next/drivers/acpi/acpica/acdebug.h

Source group: `group-001019-03bffc4238d0`
Grouped report: `Docs/researches/groups/group-001019-03bffc4238d0_research.md`

## `sources/bpf-next/drivers/acpi/acpica/acdebug.h`
- Purpose: debugger/disassembler interface declarations for ACPICA’s AML debugger.
- Important symbols/config: command metadata structs (`acpi_db_command_info`, `acpi_db_command_help`, `acpi_db_argument_info`), execution flags (`EX_*`), and large surface of `acpi_db_*` entry points for commands, object display, execution, history, and I/O.
- Dependencies: optionally includes `acdisasm.h` under `ACPI_DISASSEMBLER`; conditional return macros like `ACPI_DBR_DEPENDENT_RETURN_OK`.
- Integration role: exposes debugger front-end commands and helper routines that operate on namespace nodes, parse objects, walk states, and internal operand objects.
- Risks: large API surface tied to many internal types; behavior is highly compile-flag dependent (`ACPI_DEBUGGER`, `ACPI_DISASSEMBLER`, allocation tracking).
- Study notes: group functions by filename prefixes in comments (`dbcmds`, `dbconvert`, `dbmethod`, `dbnames`, etc.); they map directly onto source modules listed in the Makefile.
