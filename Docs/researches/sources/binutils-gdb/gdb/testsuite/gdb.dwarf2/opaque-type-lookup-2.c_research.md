# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/opaque-type-lookup-2.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/opaque-type-lookup-2.c`
Exports `char variable_a = 'a';` and `char variable_b = 'b';` with comments explaining that external DWARF will pretend they correspond to opaque struct types. Integration role is symbol lookup backing for an opaque-type resolution test; study note: symbol names intentionally match expected DWARF names to avoid minsym/debug mismatch.
