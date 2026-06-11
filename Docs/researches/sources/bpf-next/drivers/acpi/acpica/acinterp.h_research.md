# Research: sources/bpf-next/drivers/acpi/acpica/acinterp.h

Source group: `group-001019-03bffc4238d0`
Grouped report: `Docs/researches/groups/group-001019-03bffc4238d0_research.md`

## `sources/bpf-next/drivers/acpi/acpica/acinterp.h`
- Purpose: interpreter/executor interface declarations for AML object conversion, field I/O, method creation/execution helpers, stores, mutexes, debug tracing, and default region handlers.
- Important symbols/config: operand dump metadata (`acpi_exdump_info`, `ACPI_EXD_*`), conversion APIs `acpi_ex_convert_*`, execution families `acpi_ex_opcode_*`, store/resolve helpers, region handlers for system memory, I/O, PCI, CMOS, EC, SMBus, data tables.
- Dependencies: walk state, parse objects, operand objects, namespace nodes, thread state, trace enums, region types.
- Integration role: defines the runtime semantics layer that the dispatcher calls once AML has been parsed and operands resolved.
- Risks: object/type coercion and field-access routines are subtle and central; wrong implicit conversion or region access rules would affect many AML operations.
- Study notes: the `ex*` prefix taxonomy mirrors executor submodules in the Makefile; `exoparg*` groupings correspond to opcode arity.
