# Research: sources/bpf-next/arch/sh/boot/compressed/head_32.S

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/boot/compressed/head_32.S`
Purpose: 32-bit compressed-kernel entry stub that relocates itself if needed, clears BSS, sets stack, decompresses, and jumps to the real kernel. Key symbols: `startup`, `clear_bss`, `init_sr`, `stack_start`, `decompress_kernel`, `kernel_start_addr`, fake `HdrS` header block. Dependencies/integration: relies on linker symbols (`__bss_start`, `_end`, `_text`) and `decompress_kernel()` from `misc.c`; embeds bzImage-compatible header metadata for tooling/kexec parsing. Risks/study notes: relocation loop copies backward in 32-byte chunks and assumes cache/MMIO semantics per CPU; final kernel entry address differs by `CONFIG_32BIT`.
