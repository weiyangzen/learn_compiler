# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/gotop64.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/gotop64.s`
Purpose: 64-bit counterpart to `gotop32.s`. Important symbols/config: same relocation operators but with `ldx`. Dependencies/integration: ensures relocation names work with 64-bit load forms and sparc64 object semantics. Risks/study notes: any difference from 32-bit handling is intentional and ABI-driven.
