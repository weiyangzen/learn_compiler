# Research: sources/bpf-next/arch/parisc/kernel/vdso64/vdso64_wrapper.S

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/kernel/vdso64/vdso64_wrapper.S`
- Purpose: embeds the built `vdso64.so` blob into the kernel image as page-aligned data and exposes start/end markers for runtime installation.
- Important symbols/deps: `vdso64_start`, `vdso64_end`, `.incbin "arch/parisc/kernel/vdso64/vdso64.so"`, `PAGE_SIZE`, `__PAGE_ALIGNED_DATA`. Risk/study notes: integration depends on the build producing the exact `.so` path; page alignment matters for mapping and size accounting.
