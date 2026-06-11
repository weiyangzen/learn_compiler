# Research: sources/binutils-gdb/gdb/syscalls/mips-n32-linux.xml

Source group: `group-000362-f685b737a6ae`
Grouped report: `Docs/researches/groups/group-000362-f685b737a6ae_research.md`

## `sources/binutils-gdb/gdb/syscalls/mips-n32-linux.xml`
Generated MIPS n32 Linux syscall table with `groups`, using the distinctive n32 numbering band starting at 6000. Important visible traits are duplicated conceptual areas across old and newer syscall eras, time64 additions in the 6403+ range, and modern extensions such as `io_uring_*`, `pidfd_*`, `landlock_*`, `map_shadow_stack`, and `mseal`. It depends on `arch/mips/kernel/syscalls/syscall_n32.tbl`, `gdb-syscalls.dtd`, and Linux default grouping rules. Integration role is ABI-specific: GDB needs a separate table because MIPS n32 numbering differs substantially from o32/n64 and from other Linux architectures. Risks are high due to breadth and historical layering: duplicate names appear at multiple number ranges (`io_setup`, xattr family), so consumers must key by number, not assume names are unique.
