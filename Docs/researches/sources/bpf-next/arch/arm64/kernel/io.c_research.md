# Research: sources/bpf-next/arch/arm64/kernel/io.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/io.c`
Purpose: optimized aligned `memcpy_toio` implementations for 64-bit and 32-bit write-combining friendly MMIO writes. Important symbols are macro `memcpy_toio_aligned(...)` and exported helpers `__iowrite64_copy_full()` / `__iowrite32_copy_full()`. Dependencies include architecture-specific constant-copy helpers like `__const_memcpy_toio_aligned{32,64}` and the `dgh()` barrier hint after writes. Integration role: provides bulk I/O write primitives used by generic I/O APIs or drivers. Risks are alignment-sensitive semantics and reliance on compiler/macros generating the intended grouped stores. Study notes: `count` is in units of element width, not bytes.
