# Research: sources/bpf-next/tools/power/acpi/tools/acpidump/apmain.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/acpi/tools/acpidump/apmain.c`
Purpose: `acpidump` main program and option dispatcher.

Important symbols/configuration: `AP_SUPPORTED_OPTIONS` uses ACPICA getopt extensions, notably `v^`; `action_table` defers table operations so mixed `-a/-f/-n` options execute in order after global flags are processed; `-x` once disables XSDT use, twice disables XSDT dumping too; default behavior inserts `AP_DUMP_ALL_TABLES`.

Dependencies: `acpidump.h`, ACPICA init/output macros, custom getopt globals/functions, and dump/file helpers.

Integration role: top-level CLI orchestration over the lower-level table acquisition and formatting stack.

Risks/study notes: action-table overflow check is off-by-one style (`current_action > AP_MAX_ACTIONS` after increment), so the last valid insertion path deserves scrutiny; global flags alter later OSL behavior significantly.
