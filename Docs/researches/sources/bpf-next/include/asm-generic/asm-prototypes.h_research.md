# Research: sources/bpf-next/include/asm-generic/asm-prototypes.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/asm-prototypes.h`
- Purpose: declares canonical prototypes for core memory routines, undoing possible macro definitions first.
- Important symbols: extern declarations for `__memset`, `__memcpy`, `__memmove`, and standard `memset`, `memcpy`, `memmove`.
- Dependencies/integration: includes `linux/bitops.h` for `__kernel_size_t`; used where assembly or low-level code needs explicit prototypes.
- Risks/study notes: the `#undef` pattern signals that some architectures/lib headers macro-wrap these names. This header exists to force a stable callable symbol signature.
