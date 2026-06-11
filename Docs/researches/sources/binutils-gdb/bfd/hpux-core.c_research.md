# Research: sources/binutils-gdb/bfd/hpux-core.c

Source group: `group-000139-4e0d5ded2a42`
Grouped report: `Docs/researches/groups/group-000139-4e0d5ded2a42_research.md`

## `sources/binutils-gdb/bfd/hpux-core.c`
- Purpose: BFD backend for HP-UX-style core files, including threaded dumps.
- Important symbols/configuration: `hpux_core_struct` stores signal, kernel/user thread ids, command; `make_bfd_asection` creates sections at current file position; `thread_section_p` identifies `.reg/<tid>` sections; `hpux_core_core_file_p` iterates `corehead` records and handles `CORE_EXEC`, `CORE_PROC`, data/stack/text/memory-map records, aliasing the active thread’s registers to `.reg`; `core_hpux_vec` registers the target.
- Dependencies: BFD core APIs plus HP-UX headers like `<sys/core.h>`, `<sys/utsname.h>`, optional `<machine/reg.h>`; conditional logic for `CORE_ANON_SHMEM` and thread id presence.
- Integration role: decodes segmented HP-UX core streams into BFD sections that GDB can consume, including multi-thread register section naming conventions.
- Risks: parser is record-type driven and rejects unknown non-`CORE_NONE` types; section naming conflates all data-like records into `.data`, so multiple segments rely on `bfd_make_section_anyway_with_flags`; threading behavior depends on subtle `proc_info.sig != -1` semantics.
- Study notes: the `.reg` plus `.reg/<tid>` aliasing is the key GDB integration contract; comments explicitly say `.reg2` is reserved for FP regs, hence the slash naming.
