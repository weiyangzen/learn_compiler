# Research: sources/bpf-next/arch/microblaze/kernel/syscalls/Makefile

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/syscalls/Makefile`
Build machinery that turns `syscall.tbl` into exported `unistd_32.h` and kernel-internal `syscall_table.h` using shared scripts. It is the source-generation step behind the syscall ABI; ordering/build completeness matters more than runtime behavior.
