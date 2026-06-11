# Research: sources/binutils-gdb/gas/testsuite/gas/xstormy16/gcc.sh

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xstormy16/gcc.sh`
Purpose: helper script to regenerate `.d` output for `gcc.s`. Important symbols/configuration: same `gentest` structure as `allinsn.sh`, but embedded here-doc only includes three instructions and omits the fourth line visible in `gcc.s`. Dependencies/integration: depends on `as-new` and `objdump`. Risks/study: visible source/script mismatch suggests generated artifacts may intentionally represent a reduced testcase or may need synchronization.
