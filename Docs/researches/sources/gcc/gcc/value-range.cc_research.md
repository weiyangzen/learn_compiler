# Research: sources/gcc/gcc/value-range.cc

## Purpose
`value-range.cc` is the core implementation of GCC's value-range model. It defines the behavior of integer, pointer, floating, and unsupported ranges; implements bitmask reasoning; handles union/intersection/inversion/canonicalization; provides debug/print glue; and contains the main selftest coverage for the range subsystem.

## Important APIs/Data Structures
- `irange_bitmask`: known-bit abstraction with `union_`, `intersect`, `range_from_mask`, `member_p`, and compatibility helpers for legacy nonzero-bit APIs.
- `vrange` base behavior:
  - assignment and equality across dynamic subtypes
  - `varying_p`, `undefined_p`
  - default bitmask accessors
- `value_range`: stack-friendly tagged wrapper that can hold any supported `vrange` subtype via placement new.
- `irange`:
  - multirange integer representation with subrange arrays and optional explicit bitmask
  - operations `set`, `union_`, `intersect`, `invert`, `contains_p`, `singleton_p`, `update_bitmask`, `get_bitmask`
- `prange`:
  - pointer-domain range with pointer-specific canonicalization around zero/nonzero/full-domain states
- `frange`:
  - floating-domain range with endpoint intervals plus NaN-sign state and signed-zero handling
- Legacy bridge:
  - `get_legacy_range(const vrange &, tree &, tree &)` for anti-range compatibility

## Control Flow
- The file starts by defining how known-bit masks imply coarse interval ranges via `irange_bitmask::range_from_mask`.
- Dynamic dispatch is kept lightweight:
  - `vrange::operator=` and `vrange::operator==` branch by `m_discriminator`
  - `value_range` stores one concrete subtype in an in-place union buffer
- Integer range flow:
  - `set` canonicalizes `VR_RANGE` and `VR_ANTI_RANGE` into one or more monotone subranges.
  - `union_` handles fast single-pair merging, append cases, full multirange merge/sort/normalize, and bitmask union.
  - `intersect` handles singleton short-circuits, one-pair fast paths, general overlap construction, and bitmask tightening.
  - `invert` computes the complement by building gaps between adjacent subranges, with overflow-aware edge trimming.
  - `update_bitmask` and `get_bitmask` coordinate explicit known bits with interval-derived implied bits, including snapping endpoints to valid masked values.
- Floating range flow:
  - `set` and `normalize_kind` canonicalize endpoints and NaN metadata.
  - `union_` and `intersect` combine endpoint intervals plus NaN state, with dedicated handling for pure-NaN ranges.
  - `combine_zeros` resolves the subtle signed-zero cases where range endpoints touch `+0` and `-0`.
  - singleton checks refuse cases that are semantically ambiguous, including NaN and IBM long-double composite-mode edge cases.
- Pointer range flow mirrors integer style more loosely, with special recognition for zero, nonzero, and full-domain forms and a bitmask overlay.
- The file ends with extensive `CHECKING_P` selftests covering multirange unions, inversions, bitmask snapping, nonzero bits, strict enums, NaNs, infinities, signed zeros, floating intersections/unions, and global-range storage round-trips.

## Dependencies
- Depends on the declarations in [`value-range.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-range.h) and the pretty printer in [`value-range-pretty-print.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-range-pretty-print.h).
- Uses GCC tree/SSA/range infrastructure from `tree.h`, `gimple.h`, `ssa.h`, `fold-const.h`, and `gimple-range.h`.
- Relies heavily on `wide_int` arithmetic, real-number helpers, type predicates, and sign/precision metadata.

## Integration Points
- This file supplies the concrete semantics consumed by `range_query` in [`value-query.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-query.cc).
- `value-range-storage.cc` serializes and reconstructs the concrete range objects defined here.
- Pretty-printing, debug dumping, and legacy compatibility layers all depend on these implementations preserving canonical invariants.
- Because `range_op_handler` and the wider ranger engine manipulate `vrange` objects, the precision and normalization policies here directly shape GCC's dataflow reasoning.

## Risks
- Canonicalization is subtle across three domains:
  - integer anti-ranges and multiranges
  - pointer full-domain/nonzero encodings
  - floating NaN and signed-zero semantics
- The explicit bitmask overlay can be more precise than the interval endpoints, so callers that inspect only bounds can misread the actual set.
- `irange` capacity limits can force conservative merging of disjoint subranges, which preserves soundness but loses precision.
- Floating singleton logic intentionally rejects some exact-looking values because representation-level ambiguity would make propagation unsound.
- The file carries legacy interop code (`get_legacy_range`) that preserves older abstractions and increases the surface area for mismatched expectations.

## Test/Build Signals
- This file contains the strongest direct validation in the subset:
  - large `CHECKING_P` selftest coverage under `namespace selftest`
  - many `ASSERT_TRUE/ASSERT_FALSE/ASSERT_EQ/ASSERT_NE` cases across integer, pointer, and floating behavior
  - explicit test of storing a global floating range and reading it back through `get_global_range_query`
- Runtime checking is dense: `verify_range` exists for `irange`, `prange`, and `frange`, and many mutating operations re-check invariants when `flag_checking` is enabled.
- Debug helpers (`debug`, `dump_value_range`, `value_range::print`) make failures easier to localize during development.
