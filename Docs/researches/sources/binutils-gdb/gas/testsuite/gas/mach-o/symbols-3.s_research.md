# Research: sources/binutils-gdb/gas/testsuite/gas/mach-o/symbols-3.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mach-o/symbols-3.s`
Large Mach-O indirect-symbol/stub test for non-x86_64 targets: it defines normal text/data/private symbols, then populates `symbol_stubs`, `.lazy_symbol_pointer`, and `.non_lazy_symbol_pointer` sections with many `.indirect_symbol` entries, including private externs and repeated references. Integration role is symbol-table and indirect-entry generation across several visibility classes. Risk is diagnostic complexity when it fails, but the file is a strong study source for how indirect symbols are declared.
