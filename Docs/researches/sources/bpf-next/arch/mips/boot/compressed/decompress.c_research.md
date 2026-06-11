# Research: sources/bpf-next/arch/mips/boot/compressed/decompress.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/boot/compressed/decompress.c`
Purpose: core self-decompressor logic for MIPS zboot. Important symbols: `free_mem_ptr/free_mem_end_ptr`, `error()`, algorithm-specific `__decompress` inclusions, stack protector guard/fail handler, `decompress_kernel()`. Dependencies: selected decompressor backends from `lib/`, linker symbols `__image_begin/__image_end`, optional raw appended DTB support. Integration: called from `head.S` before jumping into the real kernel entry. Risks/study notes: no cache flush after decompression (`FIXME`); appended DTB placement depends on embedded image size trailer and alignment assumptions.
