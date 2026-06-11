# Research: sources/elfutils/libdwfl/dwfl_module_getsym.c

Source group: `group-004712-4dcf498ca214`
Grouped report: `Docs/researches/groups/group-004712-4dcf498ca214_research.md`

## `sources/elfutils/libdwfl/dwfl_module_getsym.c`
Fetches symbol-table entries from main and auxiliary symbol tables while normalizing indices across local/global partitions. Key logic is `__libdwfl_getsym()`, which chooses main vs aux table, handles `SHN_XINDEX`, resolves function values through EBL when requested, applies ET_REL relocation or module bias, and returns names from validated string data. Integration role is the primitive symbol accessor used by address/symbol queries; risks/study points are the combined-table index arithmetic, dependence on prior symtab caching, and the split between “resolved runtime value” and adjusted/raw `st_value`.
