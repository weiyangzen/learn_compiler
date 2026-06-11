# Research: sources/binutils-gdb/gdb/testsuite/gdb.dap/scopes.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dap/scopes.c`
Purpose: DAP scopes/locals fixture. It defines a local typedef `dei_type`, local aggregate `dei`, static local `scalar`, pointer `ptr`, and inner-block string `inner`, then breaks while still using `scalar`. Study note: one frame exposes arguments, locals, statics, typedef-origin types, and nested-block variables.
