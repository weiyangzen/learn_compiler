# Research: sources/bpf-next/arch/mips/boot/compressed/head.S

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/boot/compressed/head.S`
Purpose: compressed-kernel entry stub. Important flow: save firmware args `a0-a3`, clear BSS, set heap/stack, call `decompress_kernel`, then restore args and jump to `KERNEL_ENTRY`. Dependencies: linker symbols, boot heap/stack commons, decompressor C entry point. Integration: first executed code in `vmlinuz`. Risks/study notes: stack is a fixed 8 KiB buffer; after decompression it unconditionally jumps to configured kernel entry address.
