# Research: sources/binutils-gdb/gprofng/src/gmon_symtab.cc

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/gmon_symtab.cc`
Provides the mutable `Sym_Table` singleton plus address-based lookup/finalization logic. `get_symtab` lazy-initializes via `symtab_init`, `sym_init` explicitly zeroes float fields safely, `symtab_finalize` sorts by address, removes duplicates with global/function/static preference rules, fills missing `end_addr`, and `sym_lookup` does binary search over symbol ranges. Dependencies are the `core_text_sect`/BFD section size from corefile code and call-graph fields on `Sym`; notable study point is the duplicate-resolution policy, which is critical to how later histogram and arc attribution behave.
