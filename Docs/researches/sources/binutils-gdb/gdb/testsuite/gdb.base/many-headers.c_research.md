# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/many-headers.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/many-headers.c`
Mass-allocates many small anonymous mappings, alternating `PROT_READ|PROT_WRITE` and `PROT_NONE`, then deliberately dereferences `NULL`. Integration role is generating a process with many memory regions/headers for GDB memory-map handling. Risk is intentional crash and possible very large VM area count.
