# Research: sources/bpf-next/arch/mips/boot/compressed/decompress.h

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/boot/compressed/decompress.h`
Purpose: shared interface for compressed boot objects. Important symbols: image linker symbol declarations, debug-output APIs or no-op macros, `__appended_dtb`, `decompress_kernel()`. Integration: included by decompressor, debug, and UART glue files. Study note: debug functions compile away completely when `CONFIG_DEBUG_ZBOOT` is off.
