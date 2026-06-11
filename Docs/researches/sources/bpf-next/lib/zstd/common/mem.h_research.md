# Research: sources/bpf-next/lib/zstd/common/mem.h

Source group: `group-003990-390d31e642d9`
Grouped report: `Docs/researches/groups/group-003990-390d31e642d9_research.md`

## `sources/bpf-next/lib/zstd/common/mem.h`
- Purpose: Linux-kernel-specific memory portability layer providing basic integer typedefs plus unaligned native/endian-aware loads, stores, and byte swaps.
- Important symbols/configuration: `MEM_STATIC` is `static inline`; typedefs `BYTE`, `U16`, `U32`, `U64`, etc.; helpers such as `MEM_readLE32()`, `MEM_writeLE64()`, `MEM_readBE32()`, `MEM_swapST()`, and platform probes `MEM_32bits()`, `MEM_64bits()`, `MEM_isLittleEndian()`.
- Dependencies: kernel headers `linux/unaligned.h`, `linux/swab.h`, `linux/types.h`, and `debug.h`.
- Integration role: foundational portability primitive for nearly every entropy codec path. FSE/HUF code depends on these helpers for exact table layout, bitstream IO, and endian-safe serialization without direct libc.
- Risks: behavior is intentionally tied to Linux kernel helpers and compile-time endianness macros, so this is not a generic upstream libc implementation. Size-dependent helpers like `MEM_readLEST()` assume `size_t` is either 32 or 64 bits.
- Study notes: unlike upstream-style portability layers that may use `memcpy`, this version leans on kernel unaligned access helpers, which matters for ABI expectations inside the kernel tree.
