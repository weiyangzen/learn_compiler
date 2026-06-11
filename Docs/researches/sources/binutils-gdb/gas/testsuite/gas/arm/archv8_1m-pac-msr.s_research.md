# Research: sources/binutils-gdb/gas/testsuite/gas/arm/archv8_1m-pac-msr.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/archv8_1m-pac-msr.s`
Purpose: M-profile PAC system-register naming coverage. Important symbols/config: macro `rw_sys_reg`, many `msr/mrs` accesses to `pac_key_*` and `_ns` registers in lower/upper case, `r0`/`r9`. Dependencies: Armv8.1-M PAC system register tables and case-insensitive parsing. Integration role: validates both read/write names and aliases. Risks/study: file is almost pure namespace coverage.
