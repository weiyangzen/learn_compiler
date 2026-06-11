# Research: sources/binutils-gdb/gas/testsuite/gas/macros/nesting2.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/nesting2.s`
Another nested-definition case: macro `function` defines macro `endfunction` inline, then emits function prologue labels using parameter `\name`. It checks that inner macro definitions can coexist with later code emission. Study note: the visible body is tiny, but the nesting order is the feature under test.
