# Research: sources/gcc/gcc/bbitmap.h

## Purpose
`bbitmap.h` implements a bounded, fixed-length bitmap template intended as a lightweight replacement when a single machine integer is too small but a fully dynamic sparse `bitmap` would be unnecessary. The design emphasizes constexpr-friendly bitwise composition over dynamic allocation.

## Important APIs/data structures
- `template<int M> struct bbitmap_operators`
  - Recursive constexpr helper used to build element-wise binary operations, unary bitwise negation, zero/nonzero queries, equality checks, and single-bit construction.
- `template<> struct bbitmap_operators<0>`
  - Recursion base case that materializes the accumulated result or default boolean answer.
- Element-wise helpers:
  - `bbitmap_element_or`
  - `bbitmap_element_and`
  - `bbitmap_element_xor`
- `template<int N> class bbitmap`
  - Stores `uint64_t val[N]`.
  - Supports `operator|`, `operator&`, `operator^`, `operator~`, `operator!`, conversion to `bool`, equality/inequality, and `from_index`.
- GTY hooks:
  - `gt_ggc_mx`
  - `gt_pch_nx`
  - These are empty specializations that make the template compatible with GCC’s GC/PCH machinery.

## Control flow
- Most behavior is compile-time expression building:
  - Binary operators call `bbitmap_operators<N>::binary`, which recursively walks elements from high index to low index and constructs a new `bbitmap<N>` result.
  - `operator~` similarly delegates to recursive `bit_not`.
  - `operator bool` and `operator!` fold all words with `non_zero`.
  - `operator==` and `operator!=` fold all words with `equal`.
  - `from_index` recursively emits a bitmap with exactly one bit set if the index lands in a valid element.
- The in-place operators `|=`, `&=`, and `^=` are the only runtime loops; they iterate linearly over `val`.

## Dependencies
- Requires `uint64_t` and GCC’s GTY-related declarations from surrounding include context.
- Does not allocate memory and does not depend on `bitmap.cc` or `bitmap.h`.
- Intended to be source-compatible in usage style with larger bitmap abstractions, but is implemented independently.

## Integration points
- Suitable for frontend or middle-end data structures that need a fixed-width set with constant storage and constexpr operations.
- The empty GTY/PCH hooks allow instances to appear in GC-managed or precompiled-header-aware GCC structures without requiring special traversal behavior.
- Because `from_index` and the bitwise operators are constexpr, the type can participate in compile-time initialization paths.

## Risks
- The in-place operators return `bbitmap<N>` but use `return this;`, which is type-incompatible with the class return type and would be a correctness/build issue unless hidden by uninstantiated templates. That makes these operators a notable maintenance hazard.
- `from_index` accepts `int index` with no explicit bounds checking; out-of-range indexes produce an all-zero bitmap rather than an error, which is efficient but easy to misuse.
- Recursive template expansion scales with `N`; very large `N` values could increase compile-time cost.
- The implementation assumes 64-bit storage chunks and does not abstract over other word sizes.

## Test/build signals
- The file is header-only and contains no local tests.
- Build integration signals are the GTY/PCH hook definitions, showing the template is expected to survive GCC’s generator-based GC/PCH build steps.
- Because most behavior is templated and constexpr, coverage depends on translation units that instantiate the template with real `N` values; unused operators may escape compile-time checking.
