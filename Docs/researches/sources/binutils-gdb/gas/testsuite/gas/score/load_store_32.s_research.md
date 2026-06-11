# Research: sources/binutils-gdb/gas/testsuite/gas/score/load_store_32.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/score/load_store_32.s`
Purpose: S+core relaxation coverage for load/store, immediate loads, and stack-like pop/push patterns. Symbols/config: macro `_ls_op_pattern`; tests `lw/sw` compressed offset forms, `ldi` compression, and `lw/sw` post/pre-index patterns mapping to `pop!/push!`. Dependencies/integration: relaxation engine across multiple instruction families. Risks/study: valuable because it mixes classic compression with semantic aliases.
