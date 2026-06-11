# Research: sources/bpf-next/arch/arm/mach-rpc/include/mach/uncompress.h

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rpc/include/mach/uncompress.h`
Implements decompressor console output directly to video RAM, palette setup, ATAG/param parsing, and minimal `putc()`/`flush()` hooks for early boot. Dependencies are Acorn video memory conventions and `ll_write_char`; risks are global mutable state and boot-protocol-specific assumptions before the kernel proper is running.
