# Research: sources/bpf-next/arch/mips/boot/compressed/dbg.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/boot/compressed/dbg.c`
Purpose: generic debug-output helpers for pre-boot decompressor. Important symbols: weak `putc()`, `puts()`, `puthex()`. Dependencies: actual `putc` provider from platform-specific UART glue. Integration: used when `CONFIG_DEBUG_ZBOOT` is enabled. Risks/study notes: `puthex()` prints only 8 hex nybbles despite taking `unsigned long long`, so upper bits are dropped on 64-bit values.
