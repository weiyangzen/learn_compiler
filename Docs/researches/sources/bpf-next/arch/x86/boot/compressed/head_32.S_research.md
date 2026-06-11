# Research: sources/bpf-next/arch/x86/boot/compressed/head_32.S

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/head_32.S`
- Purpose: 32-bit compressed-kernel entry, relocation, BSS clearing, and transfer to `extract_kernel`.
- Important symbols/configuration: `startup_32`, `.Lrelocated`, local GDT, `boot_stack`; uses `LOAD_PHYSICAL_ADDR`, `BP_kernel_alignment`, `BP_init_size`.
- Dependencies/integration: entered from bootloader/setup, calls `extract_kernel`, relies on linked symbols `_bss`, `_ebss`, `_end`, `gdt`, and bootparam offsets.
- Integration role: establishes protected-mode runtime for the 32-bit decompressor, copies the compressed image to a safe place for in-place decompression, and jumps into C.
- Risks: relocation math and copy size assumptions are delicate; startup code is overwritten by page-directory area per comments; incorrect alignment or size handling would self-corrupt the decompressor.
- Study notes: code uses GOT-relative addressing because the compressed kernel is linked as PIE; after relocating itself it repoints the GDTR to the new copy before continuing.
