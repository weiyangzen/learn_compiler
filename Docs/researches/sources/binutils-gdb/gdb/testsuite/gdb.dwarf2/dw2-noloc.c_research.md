# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-noloc.c

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-noloc.c`
Purpose is to populate many global symbols whose names encode location-state scenarios like `locno`, `locempty`, and `locaddr`, both file-scope and `main`-related, resolvable and “extern” variants. Important configuration is `VALUE`, the comment explaining why some would-be externs are left defined so GCC emits them in `.symtab`, and `main_label` in `main`. Integration role is as symbol-table backing for separate DWARF that omits or empties locations. Study note: the naming convention is the important API because the actual test matrix is encoded in symbol names.
