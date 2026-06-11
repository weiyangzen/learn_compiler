# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/alias.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/alias.s`
IA-64 section/symbol alias test using `.secalias` and `.alias` with escaped string names inside `.foo`. Symbol `foo` is defined and re-aliased multiple times around `stringz`, so the integration target is alias bookkeeping, duplicate handling, and unusual quoted-name parsing rather than instruction encoding. Risk: diagnostics may depend on exact duplicate-alias semantics.
