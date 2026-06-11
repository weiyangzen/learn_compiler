# Research: sources/bpf-next/arch/microblaze/include/asm/unwind.h

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/unwind.h`
Public unwind interface: declares `struct trap_handler_info`, trap-range symbols from `entry.S`, and `microblaze_unwind()`. It is the contract between `unwind.c`, stacktrace/trap code, and assembly trap metadata; study note: `microblaze_trap_handlers` is treated like the start of a table, not a single standalone record.
