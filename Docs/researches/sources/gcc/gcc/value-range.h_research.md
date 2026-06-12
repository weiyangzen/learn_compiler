# Research: sources/gcc/gcc/value-range.h

## Purpose
`value-range.h` defines GCC's core range type system: abstract `vrange`, concrete integer/pointer/floating/unsupported range variants, known-bit support, visitor hooks, and the `value_range` stack wrapper used throughout ranger.

## Important APIs/Data Structures
- Enums:
  - `value_range_kind`: `VR_UNDEFINED`, `VR_VARYING`, `VR_RANGE`, `VR_ANTI_RANGE`, `VR_NAN`
  - `value_range_discriminator`: `VR_IRANGE`, `VR_PRANGE`, `VR_FRANGE`, `VR_UNKNOWN`
- `class vrange`: abstract base contract for all ranges.
- `class irange_bitmask`: known-bit abstraction layered on integer/pointer ranges.
- `class irange` and `template<int_range<N, RESIZABLE>>`: multirange integer representation.
- `class prange`: pointer-specific range representation.
- `class unsupported_range`: placeholder for types ranger cannot model precisely.
- `class nan_state` and `class frange`: floating range representation with NaN-sign tracking.
- `class vrange_visitor`: non-owning visitor interface.
- `class value_range`: type-erased in-place wrapper that can hold any supported subtype.
- Utility templates/functions:
  - `is_a<T>(vrange &)`
  - `as_a<T>(vrange &)`
  - `value_range::supports_type_p`

## Control Flow
- Subclasses implement the `vrange` interface for setting, combining, testing containment, checking singleton-ness, and exposing bounds.
- `value_range` wraps subtype selection:
  - by type through `init(tree type)`
  - by copy through `init(const vrange &)`
  - by explicit range-class reset through `set_range_class`
- `int_range<N, RESIZABLE>` embeds fixed storage but can optionally promote to heap-backed storage up to `HARD_MAX_RANGES`; `int_range_max` is the resizable workhorse temporary.
- Visitors flow through `vrange::accept` and `vrange_visitor` subclasses, which is how pretty-printing and similar tools avoid subtype switches in callers.
- The header also includes many inline helpers for bitmask semantics, `nan_state`, value-range wrapper operations, and constructor/destructor behavior.

## Dependencies
- Depends on GCC fundamental IL types such as `tree`, `wide_int`, `REAL_VALUE_TYPE`, and `pretty_printer`.
- Declares interfaces that the implementation files [`value-range.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-range.cc), [`value-range-storage.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-range-storage.cc), and [`value-range-pretty-print.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-range-pretty-print.cc) all extend.
- Uses GCC support macros such as `ENUM_BITFIELD`, `DISABLE_COPY_AND_ASSIGN`, and type predicates.

## Integration Points
- This header is the foundational contract shared by queries, storage, relation reasoning, expression folding, and debug printing.
- `value_query` consumers work in terms of `vrange` and `value_range` declared here.
- Storage classes are declared as friends where needed, allowing compact serialization without opening the public API wider than necessary.
- The legacy/nonzero-bit compatibility functions keep older GCC clients interoperating while newer code uses the generalized bitmask model.

## Risks
- The API is broad and heavily inline, so semantic changes here ripple into most of the range-analysis stack.
- Range subtypes expose subtly different capabilities:
  - `irange` supports precise multiranges and explicit bitmasks
  - `prange` compresses pointer-domain facts
  - `frange` must respect NaN, infinities, and signed zero
  Consumers that treat them uniformly can lose important details.
- The placement-new `value_range` wrapper is efficient but representation-sensitive; incorrect subtype initialization or destruction would be catastrophic.
- `VR_ANTI_RANGE` still exists in the public enum mostly for compatibility, while modern internals often canonicalize to explicit subranges instead.

## Test/Build Signals
- No header-local tests, but many inline paths call `verify_range` in checking builds after mutating operations.
- The implementation counterpart [`value-range.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-range.cc) contains extensive selftests that directly exercise the APIs declared here.
- The header also provides strong type-level build signals: pure virtual methods and template specializations force consumers to respect the range hierarchy correctly.
