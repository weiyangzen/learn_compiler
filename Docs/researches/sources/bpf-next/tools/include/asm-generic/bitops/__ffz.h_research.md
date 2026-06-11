# Research: sources/bpf-next/tools/include/asm-generic/bitops/__ffz.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/include/asm-generic/bitops/__ffz.h`
- Tiny wrapper defining `ffz(x)` as `__ffs(~(x))`. It provides “find first zero bit” on a word.
- Integration role: depends entirely on `__ffs` and inherits its nonzero-precondition style (`~0UL` is invalid input).
- Study note: this is one of several small kernel-compatibility shims copied into tools.
