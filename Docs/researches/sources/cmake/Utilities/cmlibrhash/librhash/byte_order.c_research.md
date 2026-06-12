# Research: sources/cmake/Utilities/cmlibrhash/librhash/byte_order.c

## Purpose
Implements byte-order conversion and low-level CPU feature helpers used across bundled librhash algorithms.

## Important APIs/data structures
- Possible fallback implementation of `unsigned rhash_ctz(unsigned x)`.
- Byte-swap/copy helpers:
  - `rhash_swap_copy_str_to_u32(...)`
  - `rhash_swap_copy_str_to_u64(...)`
  - `rhash_swap_copy_u64_to_str(...)`
  - `rhash_u32_mem_swap(...)`
- Optional CPU feature detection:
  - `has_cpu_feature(unsigned feature_bit)`
  - internal `get_cpuid_features()`

## Control flow
If compiler builtins do not provide `rhash_ctz`, the file supplies either an MSVC intrinsic-based implementation or a De Bruijn fallback. The copy/swap helpers choose fast aligned word-wise loops when pointers and lengths meet alignment constraints, otherwise they fall back to byte-wise copying with XOR-based index flipping to reverse byte order. When `HAS_INTEL_CPUID` is available, `has_cpu_feature()` lazily caches CPUID bits on first use and then tests the requested feature bit.

## Dependencies
- Includes `byte_order.h`.
- Optionally includes `<intrin.h>` or `<cpuid.h>` depending on platform/compiler.

## Integration points
- Used by concrete hash implementations like `md5.c` for endian-correct block loading and digest export.
- Exposes fallback primitives that support the macros declared in `byte_order.h`.

## Risks
- The optimized aligned-copy branches assume the caller’s length/index alignment tests are correct.
- Platform-specific builtin/intrinsic selection is broad and can be fragile on unusual compilers or architectures.
- `has_cpu_feature()` caches CPUID results in a static variable without synchronization, which is usually harmless but still a global implicit dependency.

## Test/build signals
- Build signal: many code paths are selected entirely by preprocessor feature checks.
- Runtime-related signal: the presence of both aligned fast paths and portable fallbacks indicates that performance portability matters for bundled hashes.
