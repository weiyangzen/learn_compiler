# Research: sources/bpf-next/drivers/acpi/acpica/acdispat.h

Source group: `group-001019-03bffc4238d0`
Grouped report: `Docs/researches/groups/group-001019-03bffc4238d0_research.md`

## `sources/bpf-next/drivers/acpi/acpica/acdispat.h`
- Purpose: dispatcher interface between ACPICA parser, namespace loader, and interpreter.
- Important symbols/config: prototypes grouped by subsystem prefixes `dsargs`, `dscontrol`, `dsopcode`, `dsexec`, `dsfield`, `dsload`, `dsmthdat`, `dsmethod`, `dsinit`, `dsobject`, `dspkginit`, `dsutils`, `dswscope`, `dswstate`, `dsdebug`; local/arg pseudo-name constants `NAMEOF_LOCAL_NTE`, `NAMEOF_ARG_NTE`.
- Dependencies: relies on `acpi_walk_state`, parse objects, namespace nodes, operand objects, owner IDs, and generic state from other internal headers.
- Integration role: describes the core runtime pipeline: load AML into namespace, create internal objects, execute control methods, manage operand/result/scope stacks.
- Risks: nearly every interface mutates shared walk-state/namespace state; misuse typically causes interpreter corruption rather than isolated failure.
- Study notes: this header is the best map of execution phases in ACPICA; correlate function prefixes with the Makefile object groups to navigate implementation.
