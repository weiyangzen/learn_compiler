# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/imem.s

Source group: `group-000226-d699c761813e`
Grouped report: `Docs/researches/groups/group-000226-d699c761813e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/imem.s`
Integer memory-access coverage with exported labels (`integer_memory_tests`, `integer_indexing_load`, etc.) for base, indexed, short, modified, and cache-control-like forms (`ldcwx/ldcws`) plus byte-endian store variants `stbys`. It depends on `.EXPORT`, `%sr0`, and the HPPA memory completer syntax, and integrates as core EA/parser coverage; study note is the explicit separation between ordinary, indexed, and short-memory sections.
