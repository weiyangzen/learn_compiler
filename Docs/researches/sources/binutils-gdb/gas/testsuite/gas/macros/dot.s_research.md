# Research: sources/binutils-gdb/gas/testsuite/gas/macros/dot.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/dot.s`
Exercises `.altmacro` support for unusual macro names containing dots, including `.xyz`, `x.y.z`, and even a macro named `.macro`, then purges them with `.purgem`. It also combines label syntax variants on the same lines. Risk is parser ambiguity between directives, labels, and macro invocations; study note: this is intentionally adversarial syntax coverage.
