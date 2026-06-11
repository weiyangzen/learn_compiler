# Research: sources/binutils-gdb/gdb/syscalls/riscv-linux.xml

Source group: `group-000363-ba6cd1dd9955`
Grouped report: `Docs/researches/groups/group-000363-ba6cd1dd9955_research.md`

## `sources/binutils-gdb/gdb/syscalls/riscv-linux.xml`
Generated RISC-V Linux syscall table with `groups` metadata; it is also the direct input to the canonicalization generator above. Important architecture-specific entries include `riscv_hwprobe`, `riscv_flush_icache`, `memfd_secret`, and the newer `open_tree_attr` / `file_getattr` / `file_setattr`; the visible numbering jumps from 294 to 424, so the table is intentionally sparse. Dependencies are `gdb-syscalls.dtd` and the kernel `<sys/syscall.h>` comment source, and its role is the authoritative RISC-V syscall-number inventory used by GDB tooling. Main risk is assuming generic Linux naming: the generator already has to special-case `mmap`, and more RISC-V-specific mismatches are plausible.
