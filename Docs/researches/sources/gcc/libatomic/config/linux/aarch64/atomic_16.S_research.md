# Research: sources/gcc/libatomic/config/linux/aarch64/atomic_16.S

## Purpose
Implements Linux AArch64 lock-free 128-bit atomics for libatomic, replacing older lock-based behavior with architecture-specific assembly and optional ifunc-selected feature variants.

## Important APIs/Data Structures
- Core entry points include `libat_load_16`, `libat_store_16`, `libat_exchange_16`, `libat_compare_exchange_16`, arithmetic fetch/add-sub variants, bitwise fetch/or-and-xor-nand variants, and `libat_test_and_set_16`.
- Macro families `ENTRY`, `ENTRY_ALIASED`, `ENTRY_FEAT`, `END_FEAT`, `LSE`, `LSE2`, `LSE128`, and `LRCPC3` generate either baseline or feature-suffixed symbols.
- Register aliases such as `res0/res1`, `in0/in1`, and endianness-specific `reslo/reshi` normalize the 128-bit two-register calling convention.
- Memory-order constants `RELAXED` through `SEQ_CST` are encoded as integer dispatch values.

## Control Flow
The baseline implementations use `ldxp/stxp` or `ldaxp/stlxp` retry loops, branching on the memory-order argument to choose relaxed, acquire-like, or release-like sequences. `compare_exchange_16` loads the expected pair, compares both halves, conditionally substitutes the new pair, retries on exclusive-store failure, and writes the observed value back to the expected buffer on mismatch. The arithmetic and bitwise operations follow the same pattern: load the 128-bit value, compute the new pair in registers, attempt the exclusive store, and retry until it succeeds. Later in the file, feature-specific entries replace some operations with LRCPC3, LSE2, LSE, or LSE128 instruction forms chosen by ifunc dispatch.

## Dependencies
- `auto-config.h` for build-time feature macros such as `HAVE_IFUNC`.
- AArch64 instruction-set extensions: baseline LSE, optional LSE2, optional LSE128, and optional LRCPC3.
- Host configuration headers that mark `N == 16` operations as handled here.

## Integration Points
`config/linux/aarch64/host-config.h` routes all 128-bit atomic operations to this assembly by setting `DONE` for `N == 16` and defining ifunc conditions. When ifuncs are disabled, `ENTRY_ALIASED` also emits the public `__atomic_*` aliases directly. This file therefore forms the actual implementation behind AArch64 16-byte atomic entry points across load/store, exchange, compare-exchange, fetch-op, and test-and-set APIs.

## Risks
The baseline 128-bit load path performs an exclusive load/store pair, which implicitly writes the location and therefore requires the target address to be writable even for loads. Feature dispatch correctness is critical: selecting an LSE128 or LRCPC3 variant on unsupported hardware would trap, while failing to select one loses the intended performance gain. Because the file encodes many operations by macro-generated symbol families, it is easy to miss a variant when changing calling conventions or memory-order semantics.

## Test/Build Signals
Assembly builds should emit both baseline and feature-suffixed symbols when `HAVE_IFUNC` is enabled. Runtime validation should cover 16-byte atomic conformance, ifunc dispatch on CPUs with and without LSE2/LSE128/LRCPC3, and writable-versus-readonly load corner cases noted in the file comment. Performance comparisons against the old lock-based path are also an intended signal for this implementation.
