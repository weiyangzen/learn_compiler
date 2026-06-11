# Research: sources/binutils-gdb/gas/testsuite/gas/macros/strings.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/strings.s`
Macro string-substitution test: macro `M` emits `"\arg1"` into `.ascii`, then is called with escaped quotes, a quoted string, and a bare token `baz`. It probes how macro substitution interacts with string literal quoting rules. Risk is lexer escaping rather than code emission.
