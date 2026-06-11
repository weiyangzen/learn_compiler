# Research: sources/binutils-gdb/config/inttypes-pri.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/inttypes-pri.m4`
Purpose: detect broken `PRI*` macros in `<inttypes.h>`.

Important symbols/configuration: `gt_INTTYPES_PRI`; defines `PRI_MACROS_BROKEN`. Dependencies: `gt_HEADER_INTTYPES_H`, compile test assigning `PRId32` to `char *`. Integration role: protects formatting code from non-string PRI macro definitions. Risks/study notes: targeted at known AIX-era breakage.
