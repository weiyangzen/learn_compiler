# Research: sources/bpf-next/arch/nios2/boot/compressed/head.S

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/nios2/boot/compressed/head.S`
- Purpose/integration: decompressor entry point. It disables interrupts, invalidates caches, self-relocates to linked address if needed, clears BSS, sets a temporary stack, calls `decompress_kernel`, flushes caches again, and jumps to the real kernel entry.
- Key symbols/deps: `_start`, relocation check via `nextpc`, cache loops using `initi/initd/flushd/flushi/flushp`, saved boot args in `r4-r7`, jump target `(CONFIG_NIOS2_MEM_BASE | CONFIG_NIOS2_KERNEL_REGION_BASE)`, and a fake bzImage header blob.
- Risks/study notes: output must not overlap the executing decompressor image, per file comment. Stack sizing assumes >32K is enough for decompression.
