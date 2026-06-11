# Research: sources/bpf-next/tools/include/asm-generic/bitsperlong.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/include/asm-generic/bitsperlong.h`
- Defines `BITS_PER_LONG` for tools builds by comparing compiler-provided long width with UAPI `__BITS_PER_LONG`. Also provides `BITS_PER_LONG_LONG` and `small_const_nbits()`.
- Integration role: foundational header for many bit and bitmap helpers. It catches architecture/config mismatches with a compile-time `#error`.
- Study note: this is a pure compile-time consistency layer.
