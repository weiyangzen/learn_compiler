# Research: sources/binutils-gdb/libdecnumber/decSingle.c

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libdecnumber/decSingle.c`
- Purpose: instantiates shared decFloat support for 32-bit `decSingle`.
- Important symbols/configuration: maps generic names/constants to `DECSINGLE_*`; also defines next-wider format macros (`DECWBYTES`, `DECWPMAX`, etc.) for widening conversions to `decDouble`.
- Dependencies/integration: includes `decCommon.c` but intentionally not `decBasic.c`, matching the comment that decimal32 lacks arithmetic support here.
- Risks/study notes: this file mainly exposes conversion/inspection functionality; arithmetic omission is intentional and visible in the header.
