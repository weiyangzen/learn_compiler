# Research: sources/bpf-next/tools/power/acpi/tools/acpidump/Makefile

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/acpi/tools/acpidump/Makefile`
Purpose: build/install recipe for `acpidump`.

Important symbols/configuration: `TOOL_OBJS` aggregates ACPICA utility objects plus local OSLs and helpers such as `oslinuxtbl.o`, `cmfsize.o`, `getopt.o`; `CFLAGS += -DACPI_DUMP_APP -I.`; installs man page `acpidump.8`.

Dependencies: ACPICA sources from kernel tree via `vpath`, plus shared tool rules.

Integration role: defines the complete link set that turns ACPICA core code and Linux-specific OSL pieces into the table-dumping utility.

Risks/study notes: object list shows the real dependency surface of `acpidump`; missing any OSL helper would break runtime table discovery or formatting.
