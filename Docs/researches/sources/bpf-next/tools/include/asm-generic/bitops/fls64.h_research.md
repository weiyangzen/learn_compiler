# Research: sources/bpf-next/tools/include/asm-generic/bitops/fls64.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/include/asm-generic/bitops/fls64.h`
- 64-bit `fls64()` wrapper with separate 32-bit and 64-bit `long` implementations. On 64-bit builds it is just `__fls(x) + 1`, on 32-bit it splits the high word first.
- Dependency: relies on `BITS_PER_LONG`, `fls()`, and `__fls()`.
- Study note: a small but important portability shim for tools code that wants kernel-like bit APIs.
