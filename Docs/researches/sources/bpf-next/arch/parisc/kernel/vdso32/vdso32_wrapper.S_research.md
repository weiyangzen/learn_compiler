# Research: sources/bpf-next/arch/parisc/kernel/vdso32/vdso32_wrapper.S

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/vdso32/vdso32_wrapper.S`
- Purpose/integration: Embeds the built `vdso32.so` into the kernel image as page-aligned binary data.
- Key symbols/deps/risks/study notes: exports `vdso32_start` and `vdso32_end` around an `.incbin` of the built shared object. `vdso.c` depends directly on these symbols to map vDSO pages into user space.
