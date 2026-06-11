# Research: sources/bpf-next/lib/siphash.c

Source group: `group-003982-01f7dcbc0e72`
Grouped report: `Docs/researches/groups/group-003982-01f7dcbc0e72_research.md`

## `sources/bpf-next/lib/siphash.c`
- Purpose: kernel implementation of SipHash PRF and HalfSipHash variants, including aligned/unaligned byte-stream hashing and fixed-arity integer helpers.
- Important symbols: `PREAMBLE`/`POSTAMBLE`, `__siphash_aligned()/unaligned()`, `siphash_{1,2,3,4}u64`, `siphash_{1,3}u32`, and `hsiphash_*` families with architecture-dependent implementations.
- Dependencies/config: depends on `linux/siphash.h` constants/permutation macros, endian/unaligned access helpers, `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`, `CONFIG_DCACHE_WORD_ACCESS`, and `BITS_PER_LONG`.
- Integration role: common keyed hashing primitive for hashtables and short-message integrity/randomization use cases across the kernel.
- Risks: security properties differ by variant: SipHash2-4 is the secure PRF path, while HalfSipHash1-3 / SipHash1-3 here are explicitly weaker and only suitable for hashtable-style use. The 64-bit build aliases HalfSipHash to SipHash1-3 for performance, so ABI/API consumers must not assume identical internal structure across architectures.
- Study notes: most code duplication comes from tail-byte loading and 32-bit vs 64-bit state width. The fixed-arity helpers are just manually inlined message schedules around the same round macros.
