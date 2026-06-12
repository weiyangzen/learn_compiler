# Research: sources/gcc/gcc/algol68/a68-low-chars.cc

## Purpose
`a68-low-chars.cc` lowers Algol 68 character operations. It defines skip and maximum values, validates integer-to-character conversion for `REPR`, converts characters back to integers for `ABS`, and emits comparison trees for ordering/equality.

## Important APIs and data structures
- `a68_get_char_skip_tree`: returns `' '` as the skip character.
- `a68_char_max`: returns Unicode scalar-value upper bound `0x10FFFF`.
- `a68_char_repr`: validates an integer as a Unicode code point and either converts it or emits a runtime invalid-character error.
- `a68_char_abs`: converts a character to `INT`.
- Comparison helpers: `a68_char_eq`, `a68_char_ne`, `a68_char_lt`, `a68_char_le`, `a68_char_gt`, `a68_char_ge`.
- `a68_char_type` is represented as a 32-bit unsigned scalar chosen earlier by language init.

## Control flow
- Skip/max/compare helpers are straight tree builders.
- `a68_char_repr` is the central routine: it saves the input once, computes valid Unicode ranges `[0, 0xD7FF]` and `[0xE000, 0x10FFFF]`, negates that validity test, builds a runtime libcall to `A68_LIBCALL_INVALIDCHARERROR`, and returns a `COMPOUND_EXPR` that performs the check before yielding the converted value.
- Source filename and line are pulled from parse-tree metadata for diagnostics/runtime error context.

## Dependencies
- GCC tree/folding and location machinery.
- `a68.h` helpers for node locations, runtime-libcall construction, and Algol scalar type globals.

## Integration points
- Consumed by operator lowering for `CHAR`/`STRING` semantics and by any parsed `REPR`, `ABS`, or comparison operations on characters.
- Runtime error path integrates with the Algol runtime library rather than GCC diagnostics alone.

## Risks
- Character validity is tied to Unicode scalar values and UCS-4 identity encoding; any alternate runtime encoding model would invalidate this implementation.
- Skip is fixed to space rather than NUL, which is language-specific and must stay aligned with runtime/library expectations.
- `a68_char_repr` raises runtime errors, not compile-time diagnostics, even for statically known invalid constants unless later GCC folding eliminates the path.

## Test/build signals
- Runtime-check signal comes from `A68_LIBCALL_INVALIDCHARERROR`.
- Build signal is mostly type correctness around `a68_char_type` and successful folding of conditionals/compound expressions.
- No embedded tests exist here; Unicode edge cases are the obvious validation surface.
