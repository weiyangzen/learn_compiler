# Research: sources/bpf-next/arch/parisc/kernel/vdso64/Makefile

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/vdso64/Makefile`
- Purpose/integration: 64-bit counterpart to the vDSO32 build rules, using the native compiler/toolchain and generating `vdso64.so` plus offsets.
- Key symbols/deps/risks/study notes: same general pattern as the 32-bit makefile, but with native `CC`/`NM` and no `CROSS32CC`. Important integration point is the generated `include/generated/vdso64-offsets.h`, which visible sources such as signal handling can use for symbol placement.
