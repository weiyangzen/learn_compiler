# Research: sources/bpf-next/arch/x86/include/asm/io_bitmap.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/io_bitmap.h`
Defines per-task I/O-permission bitmap state and helpers for sharing, exit cleanup, and TSS bitmap update/invalidation. It links thread I/O permissions to the CPU TSS and optional paravirt override hooks; the invalidation strategy depends on moving `io_bitmap_base` outside the TSS limit.
