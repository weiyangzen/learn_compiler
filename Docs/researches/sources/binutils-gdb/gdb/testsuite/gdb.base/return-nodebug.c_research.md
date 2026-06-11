# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/return-nodebug.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/return-nodebug.c`
Purpose: caller side of a no-debug return-value test parameterized by `TYPE_NOSPACE*` macros. It declares external `TYPE func(void)`, stores the result in global `t`, calls empty `marker()`, and returns; integration depends on build-time macro substitution and the companion definition file. Risk/study note: type spelling is intentionally macro-driven to cover ABI return conventions for unusual scalar types.
