# Research: sources/coccinelle/bundles/pyml/pyml-current/numpy.mli

## Purpose
Declares the public API for PyML's zero-copy NumPy/bigarray bridge and documents the supported kind/layout mappings.

## Important APIs/Data Structures
- Conversion functions `of_bigarray`, `to_bigarray`, and `to_bigarray_k`.
- Existential packaging records `('a,'b,'c) to_bigarray` and `'r to_bigarray_k`.
- Introspection utilities `compare_kind`, `compare_layout`, and `check_kind_and_layout`.

## Control Flow
The interface offers two conversion styles: a checked direct conversion when expected kind/layout are known, and a polymorphic callback style when they are not. The comments explicitly explain supported kind mappings and the zero-copy sharing model.

## Dependencies
Depends on `Bigarray` and `Py.Object.t`.

## Integration Points
This is the user-facing contract for PyML's NumPy support, used by downstream code that wants to move arrays between Python and OCaml without copies.

## Risks
The supported-type table is constrained and excludes some intuitive cases such as OCaml `int`, so callers need to respect the documented mapping. Because sharing is in-place, aliasing and mutation effects cross the language boundary.

## Test/Build Signals
Interface/implementation signature matching is the build-time check. Functional validation is expected from the NumPy-specific test targets referenced in the upstream Makefile.
