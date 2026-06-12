# Research: sources/gcc/gcc/m2/gm2-gcc/m2linemap.h

## Purpose
`m2linemap.h` defines the C/C++ interface for gm2 line-map and diagnostic helpers layered over GCC `location_t` support.

## Important APIs/data structures
- Public APIs cover file/line lifecycle, location creation, source lookup, and diagnostics.
- It exports both `m2linemap_*` names and shorter aliases such as `UnknownLocation`, `BuiltinsLocation`, `ErrorAt`, `ErrorAtf`, `WarningAtf`, and `NoteAtf`.
- Includes `input.h`, making the dependency on GCC location types explicit.

## Control flow
- No runtime logic is implemented here.
- The interface is stateful in design because callers are expected to bracket parsing with `StartFile`/`EndFile` and refresh current line state with `StartLine`.

## Dependencies
- GCC `input.h` for `location_t`.
- Matching implementation in `m2linemap.cc` and Modula-2 declaration surface in `m2linemap.def`.

## Integration points
- Included by gm2 parser, semantic, and diagnostic code.
- The shorter alias exports suggest some consumers use this module as a convenience layer instead of spelling the full `m2linemap_*` names.

## Risks
- The header declares the short alias functions, but those aliases are not implemented in the provided `m2linemap.cc` excerpt. That suggests either missing implementation elsewhere or stale declarations.
- `m2linemap_GetLocationColumn` is declared twice.
- The diagnostic wrappers in the header use non-varargs signatures for `m2linemap_ErrorAtf`, `m2linemap_WarningAtf`, and `m2linemap_NoteAtf`, but the short alias functions are declared variadic. That asymmetry complicates expectations.

## Test/build signals
- No tests are embedded here.
- Build correctness depends on the implementation and any alias definitions staying synchronized with the declarations in this header.
