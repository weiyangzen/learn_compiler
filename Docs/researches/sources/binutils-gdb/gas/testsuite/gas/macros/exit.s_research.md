# Research: sources/binutils-gdb/gas/testsuite/gas/macros/exit.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/exit.s`
Checks `.exitm` outside a macro body, while also defining macro `MAC` containing an invalid opcode that should never matter if `.exitm` handling is correct. This is essentially a directive-context test. Risk is control-flow in macro processor rather than opcode parsing.
