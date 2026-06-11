# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/parse/stdreg.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/stdreg.s`
- Purpose: Standard register alias parsing (`%sp`, `%rp`, `%dp`, `%ret0`, `%arg0`, etc.).
- Important symbols/configuration: Simple function `foo` loads immediate `15` into standard aliases.
- Dependencies/integration: Tests alias mapping to underlying HPPA registers inside normal code.
- Risks/study notes: Good quick reference for accepted builtin register names.
