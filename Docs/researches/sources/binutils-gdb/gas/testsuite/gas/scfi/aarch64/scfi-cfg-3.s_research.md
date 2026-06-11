# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-cfg-3.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-cfg-3.s`
Purpose: CFG creation testcase where a basic block may contain only a symbol ginsn. Symbols/config: `main`; branch structure with labels `.L2/.L3/.L5` and standard epilogue. Dependencies/integration: CFG should include fallthrough through label-only blocks. Risks/study: subtle for internal IR builders.
