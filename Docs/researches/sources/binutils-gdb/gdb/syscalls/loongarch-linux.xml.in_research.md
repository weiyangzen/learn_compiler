# Research: sources/binutils-gdb/gdb/syscalls/loongarch-linux.xml.in

Source group: `group-000362-f685b737a6ae`
Grouped report: `Docs/researches/groups/group-000362-f685b737a6ae_research.md`

## `sources/binutils-gdb/gdb/syscalls/loongarch-linux.xml.in`
Raw input form of the LoongArch table. It preserves the syscall ordering and numbering of the generated file but strips all `groups`, so it is the architecture ABI list before semantic enrichment. Dependencies are the kernel `<sys/syscall.h>` export and `gdb-syscalls.dtd`; the visible DOCTYPE here again uses `feature`, not `syscalls_info`. Integration role is similar to the i386 `.in`: baseline data for generation. Risk centers on the sparse/modern ABI surface: because numbering is dense and relatively new, any kernel update likely lands here first, and missing downstream grouping rules would show up only in the generated `.xml`.
