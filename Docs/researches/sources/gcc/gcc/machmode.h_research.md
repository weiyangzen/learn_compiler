# Research: sources/gcc/gcc/machmode.h

## Purpose
Exposes GCC's machine-mode type system: mode classes, strongly typed wrappers around `machine_mode`, table accessors for size/precision/alignment, and helper routines for mode queries and conversions.

## Important APIs/data structures
- Global generated tables: `mode_size`, `mode_precision`, `mode_inner`, `mode_nunits`, `mode_next`, `mode_wider`, `mode_2xwider`, `mode_complex`, `mode_base_align`, `class_narrowest_mode`, and others.
- Mode classification macros: `INTEGRAL_MODE_P`, `FLOAT_MODE_P`, `VECTOR_MODE_P`, `SCALAR_INT_MODE_P`, fixed-point predicates, etc.
- Template wrappers: `mode_traits`, `opt_mode<T>`, `pod_mode<T>`, plus conversion helpers `is_a`, `as_a`, `dyn_cast`.
- Typed mode classes: `scalar_int_mode`, `scalar_float_mode`, `scalar_mode`, `complex_mode`, `fixed_size_mode`.
- Selection helpers: `mode_for_size`, `int_mode_for_size`, `float_mode_for_size`, `related_vector_mode`, `get_best_mode`, `get_mode_alignment`.

## Control flow
- Mostly inline query logic over generated arrays and predicates.
- `opt_mode<T>` models optional typed modes with `exists`, `require`, and fallback accessors.
- `GET_MODE_*` helpers abstract fixed-size vs polynomial-size mode representations.

## Dependencies
- Includes `mode-classes.def`.
- Depends on generated enums and tables such as `NUM_MACHINE_MODES`, `E_VOIDmode`, `BLKmode`, and `mode_*_inline` helpers.
- Uses GCC support types like `poly_uint16`, `poly_uint64`, and `HOST_WIDE_INT`.

## Integration points
- Central header for both RTL and tree-level code, as noted in its file comment.
- Generated data from `machmode.def` and mode-generation tooling feeds this API surface.

## Risks
- This file is tightly coupled to generated tables and enum layouts; small inconsistencies can corrupt wide areas of GCC.
- The API mixes templates, macros, and target-specific assumptions, making maintenance subtle.
- Several helpers assume callers provide compatible mode classes; misuse is often caught only by checking assertions in validating builds.

## Test/build signals
- A broad build signal: much of GCC depends on this header compiling cleanly.
- Checking builds and target regressions are important because many safety conditions rely on assertions and generated table consistency.
