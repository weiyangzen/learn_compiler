# Research: sources/binutils-gdb/gdb/syscalls/riscv-linux.xml.in

Source group: `group-000363-ba6cd1dd9955`
Grouped report: `Docs/researches/groups/group-000363-ba6cd1dd9955_research.md`

## `sources/binutils-gdb/gdb/syscalls/riscv-linux.xml.in`
Ungrouped source template for the RISC-V syscall table, mirroring the numeric inventory of `riscv-linux.xml` but omitting `groups`. Important content is the raw syscall namespace, including the same RISC-V-specific and newest filesystem-attribute calls, which makes it the simpler provenance layer for generation. It depends on `gdb-syscalls.dtd` and the same kernel header source comment, and integrates as the pre-enrichment form of the final XML. Study note: because the generator script reads `riscv-linux.xml`, not this file, synchronization between template and final XML matters.
