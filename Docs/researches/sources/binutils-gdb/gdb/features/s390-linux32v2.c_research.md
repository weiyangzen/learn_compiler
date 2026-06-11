# Research: sources/binutils-gdb/gdb/features/s390-linux32v2.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390-linux32v2.c`
Generated 31-bit ESA/390 Linux description with both `last_break` and `system_call`. Compared with `v1`, it adds a 32-bit `system_call` register at regnum 53. Integration role is another versioned register ABI for GDB’s S/390 Linux support. Risk is mistaken fallback: using `v1` against a `v2` producer would shift expectations about trailing registers.
