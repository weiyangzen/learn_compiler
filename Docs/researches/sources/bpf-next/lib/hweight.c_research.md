# Research: sources/bpf-next/lib/hweight.c

Source group: `group-003974-3b4f15e3995f`
Grouped report: `Docs/researches/groups/group-003974-3b4f15e3995f_research.md`

## `sources/bpf-next/lib/hweight.c`
- Purpose: software fallbacks for Hamming weight (population count) on 8/16/32/64-bit values.
- Important symbols: `__sw_hweight8()`, `__sw_hweight16()`, `__sw_hweight32()`, `__sw_hweight64()`.
- Dependencies: bit-width macros such as `BITS_PER_LONG` and optional `CONFIG_ARCH_HAS_FAST_MULTIPLIER`.
- Integration role: supplies generic popcount implementations for architectures or call sites that do not use specialized instructions.
- Risks: implementation is compile-time specialized by word size, so unsupported `BITS_PER_LONG` values would not produce a meaningful 64-bit path; otherwise logic is straight bit-hack arithmetic with no dynamic state.
- Study notes: the fast-multiplier variants use the standard parallel bit-count reduction followed by multiply-and-shift; the non-multiplier variants continue reduction with adds.
