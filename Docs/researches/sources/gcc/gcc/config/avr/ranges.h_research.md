# Research: sources/gcc/gcc/config/avr/ranges.h

## Purpose
`ranges.h` implements a lightweight finite-range set abstraction for integer intervals. It is explicitly designed as a safer and simpler alternative to GCC's generic value-range facilities for AVR use cases where the domain is a bounded integer interval and the number of subranges stays very small.

## Important APIs/Data Structures
- `struct Ranges`: owns domain bounds `m_min`/`m_max`, a normalized `std::vector<SubRange>`, and an optional `tag`.
- `struct SubRange`: inclusive `[lo, hi]` interval with `intersect()` and `cardinality()`.
- `enum initial_range { EMPTY, ALL }`: chooses initial contents.
- `Ranges::NBitsRanges(...)`: constructs a domain corresponding to signed or unsigned `N`-bit integers.
- Set operations: `intersect`, `invert`, `minus`, `union_`.
- Query/constructor helper: `truth(rtx_code cmp, T val, bool strict)`.

## Control Flow
- Construction establishes a fixed domain and optionally seeds the full domain.
- `push` clips inserted intervals to the domain and omits empty ranges.
- `intersect` swaps out the current vector and rebuilds it from pairwise intersections.
- `invert` computes the complement within the fixed domain.
- `minus` and `union_` are expressed in terms of complement and intersection, keeping the implementation compact.
- `truth` converts a comparison against a constant into the corresponding subset of the domain, with optional signedness assertions.

## Dependencies
- Depends on GCC infrastructure types and helpers such as `HOST_WIDE_INT`, `gcc_assert`, `dump_file`, `rtx_code`, `reverse_condition`, and AVR-specific predicates `avr_strict_signed_p` / `avr_strict_unsigned_p`.
- Uses C++ standard library components `std::vector`, `std::max`, `std::min`, and `std::swap`.

## Integration Points
- The file comment says it is used in the AVR context where `size() <= 3`; that strongly suggests backend analyses rely on small bounded sets rather than arbitrary-value ranges.
- It is intentionally isolated from GCC's main value-range system, so callers can perform complement and truth-set reasoning without the instability noted in the comments.

## Risks
- Complexity is quadratic in the number of subranges, so the design assumes tiny range counts. Reusing it for unconstrained dataflow would scale badly.
- The normalization invariant is crucial. If callers manipulate `ranges` directly instead of using operations, correctness collapses.
- `NBitsRanges` shifts by `n_bits`; invalid bit widths would be dangerous, though guarded by assertions and intended usage.

## Test/Build Signals
- Build signal: header-only utility that requires GCC and AVR helper context.
- High-value unit tests would cover normalization, complement at domain edges, signed versus unsigned `truth()` behavior, and De Morgan-derived `minus`/`union_`.
- Dump-based debugging through `print()` and `check()` is a useful internal signal for backend development builds.
