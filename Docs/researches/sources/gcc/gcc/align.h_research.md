# Research: sources/gcc/gcc/align.h

## Purpose
`align.h` defines small utility types used to represent code-alignment option values, especially the `-falign-*` family. It packages logarithmic alignment and maximum skip values into reusable target-facing structures.

## Important APIs/Data Structures
- `align_flags_tuple`
  - fields: `log`, `maxskip`
  - methods: `normalize()`, `get_value()`
- `align_flags`
  - `levels[2]` stores two alignment tiers
  - constructor initializes both levels and normalizes them
  - static `max(...)` returns the componentwise maximum of two configurations
- Constants:
  - `MAX_CODE_ALIGN`
  - `MAX_CODE_ALIGN_VALUE`

## Control Flow
- `align_flags_tuple::normalize` caps `maxskip` to `2^log - 1`, enforcing the invariant that skip never exceeds the alignment window.
- `align_flags::normalize` applies that normalization to both stored levels.
- `align_flags::max` computes a merged configuration by taking the maximum `log` and `maxskip` at each level, then returns a normalized `align_flags` instance via the constructor.

## Dependencies
- Relies on GCC's `MAX` macro from surrounding headers/includes.
- Otherwise self-contained and data-oriented.

## Integration Points
- Used by target-dependent code and option handling to store parsed alignment policy in a stable representation.
- The two-level representation suggests integration with sites that support primary/secondary alignment heuristics rather than a single scalar knob.

## Risks
- `get_value()` returns `maxskip + 1`, which only makes sense if callers preserve the normalization invariant; bypassing `normalize()` would produce inconsistent semantics.
- `1 << log` assumes `log` stays within a safe integer range; the header mitigates this operationally with `MAX_CODE_ALIGN`, but enforcement depends on callers.
- The API is minimal and does not encode invalid-state prevention beyond normalization, so misuse is possible if fields are mutated directly.

## Test/Build Signals
- Header-only utility with no embedded assertions or tests.
- The explicit normalization helpers are the main correctness signals.
- Build impact is low: no external dependencies beyond basic GCC macros and integer types.
