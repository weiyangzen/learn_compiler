# Research: sources/bpf-next/tools/power/acpi/tools/acpidbg/Makefile

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/acpi/tools/acpidbg/Makefile`
Purpose: build recipe for the `acpidbg` userspace AML debugger interface tool.

Important symbols/configuration: `TOOL=acpidbg`; `vpath` pulls sources from ACPICA driver code, common helpers, service layers, and local dir; `CFLAGS` enable `ACPI_APPLICATION`, `ACPI_SINGLE_THREAD`, and `ACPI_DEBUGGER`; links with `-lpthread`.

Dependencies: shared ACPI tool config/rules in `../../Makefile.config` and `../../Makefile.rules`.

Integration role: packages a small frontend against ACPICA debugger/runtime code imported from the kernel tree.

Risks/study notes: macro selection controls substantial behavior in `osunixxf.c` and related ACPICA code; despite `ACPI_SINGLE_THREAD`, pthread is still linked.
