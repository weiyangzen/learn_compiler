# Research: sources/gcc/gcc/convert.h

## Purpose

`convert.h` is the narrow public interface for the conversion helpers implemented in `convert.cc`. It declares the tree-conversion entry points used by the rest of GCC and provides inline `nofold` wrappers for callers that need explicit conversions without aggressive folding.

## Important APIs and Data Structures

- `convert_to_integer`, `convert_to_pointer`, `convert_to_real`, `convert_to_fixed`, `convert_to_complex`, `convert_to_vector`: main conversion APIs by target type family.
- `convert_to_integer_maybe_fold`, `convert_to_pointer_maybe_fold`, `convert_to_real_maybe_fold`, `convert_to_complex_maybe_fold`: same conversions with a caller-controlled fold flag.
- Inline wrappers `convert_to_integer_nofold`, `convert_to_pointer_nofold`, `convert_to_real_nofold`, `convert_to_complex_nofold`: convenience shims that hardcode `false`.
- `preserve_any_location_wrapper`: exported helper for callers that need folded constants rewrapped with source locations.

The interface is intentionally `tree`-centric; there are no local structs or enums here.

## Control Flow

There is almost no runtime control flow in this header. It serves as a declaration layer plus four inline helpers. Each inline helper simply forwards to the corresponding `*_maybe_fold` routine with `false`, making the "do not fold" request explicit at the call site while keeping the implementation centralized in `convert.cc`.

## Dependencies

- Depends on the globally visible `tree` type and related declarations already being available to includers.
- Couples directly to `convert.cc`, which provides all non-inline implementations.

## Integration Points

- Front ends and middle-end code include this header when they need type-directed tree conversions without reimplementing conversion semantics.
- The presence of both always-folding and maybe-folding APIs is an integration choice: it lets callers pick between canonicalization and structure preservation depending on phase and diagnostic needs.
- `preserve_any_location_wrapper` being public signals that location-wrapper fidelity matters outside the implementation file itself.

## Risks

- The header relies on transitive availability of `tree`; include-order mistakes elsewhere can surface here.
- The inline `nofold` wrappers are simple, but if the implementation contract of `*_maybe_fold` changes, these wrappers inherit that behavior automatically.
- Because this file is the public contract, mismatches between declarations here and implementation in `convert.cc` would create broad compile failures.

## Test/Build Signals

- This header should compile cleanly anywhere GCC's core tree types are available; most validation comes indirectly from downstream compilation.
- The inline wrappers are thin enough that test value comes from integration tests in users of `convert.cc` rather than isolated unit tests.
- Any signature drift is likely to be caught immediately by compiler-wide builds because these functions are common utility entry points.
