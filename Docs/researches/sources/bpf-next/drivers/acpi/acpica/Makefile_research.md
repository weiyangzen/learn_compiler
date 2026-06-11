# Research: sources/bpf-next/drivers/acpi/acpica/Makefile

Source group: `group-001019-03bffc4238d0`
Grouped report: `Docs/researches/groups/group-001019-03bffc4238d0_research.md`

## `sources/bpf-next/drivers/acpi/acpica/Makefile`
- Purpose: build manifest for ACPICA core inside the kernel ACPI subsystem.
- Important symbols/config: `ccflags-y := -D_LINUX -DBUILDING_ACPICA`; debug flag `-DACPI_DEBUG_OUTPUT`; warning suppression for `tbfind.o`; umbrella object `obj-y += acpi.o`.
- Dependencies: object lists are grouped by ACPICA subsystems: dispatcher (`ds*`), events (`ev*`), executor/interpreter (`ex*`), hardware (`hw*`), namespace (`ns*`), parser (`ps*`), resources (`rs*`), tables (`tb*`), utilities (`ut*`), debugger (`db*`).
- Integration role: collapses many ACPICA translation units into `acpi.o`, and gates optional pieces with `CONFIG_PCI`, `CONFIG_ACPI_DEBUGGER`, and `ACPI_FUTURE_USAGE`.
- Risks: feature surface is compile-time sensitive; missing config symbols change available prototypes/behavior across headers; `ACPI_FUTURE_USAGE` is a nonstandard gate that may hide dormant code paths.
- Study notes: this file is the map for the header set below; object prefixes correspond closely to subsystem headers like `acdispat.h`, `acevents.h`, `acinterp.h`, `acnamesp.h`, and `acparser.h`.
