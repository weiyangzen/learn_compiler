# Research: sources/gcc/gcc/m2/gm2-gcc/m2expr.def

## Purpose
`m2expr.def` is the Modula-2 definition-module contract for the gm2 expression builder. It exposes a broad foreign interface for constructing GCC expression trees from Modula-2-side code.

## Important APIs/data structures
- The module defines procedural types such as `BuildBinCheckProcedure`, `BuildBinProcedure`, `BuildUnaryProcedure`, and set-operation callback signatures. These types document the higher-order helper style used by gm2’s Modula-2 code.
- The exported surface is extensive and tracks `m2expr.cc`: arithmetic, comparisons, set operations, addressing, array/field access, constant parsing, size queries, zero/one constructors, and initialization.
- Imported C-facing types are `tree`, `location_t`, `CharStar`, and `ConstCharStar`.

## Control flow
- No executable logic is present in the definition module.
- The comments document several higher-level workflows:
  - initialization via `init`,
  - checked vs unchecked arithmetic builders,
  - statement-oriented helpers such as set membership branches,
  - dialect-sensitive division/modulus builders.

## Dependencies
- Imports GCC and C data types from `gcctypes` and `CDataTypes`.
- Depends on a matching C/C++ export surface in `m2expr.h` and `m2expr.cc`.

## Integration points
- This is a core bridge module: Modula-2 parts of gm2 can drive almost the full expression builder without reimplementing GCC tree details.
- The declared callback types suggest it integrates with other Modula-2 modules that assemble control-flow or set-processing loops around C-backed primitives.

## Risks
- Because the surface is so wide, interface drift is likely. Any mismatch between `.def`, `.h`, and `.cc` can be hard to spot.
- Some procedures documented here, such as several set-loop helpers, are not visible in the public C header excerpt, indicating the definition module may expose more than C callers do.
- The semantic complexity of checked arithmetic is not represented by the signature alone, so callers can easily misuse checked vs unchecked forms.

## Test/build signals
- No tests live in this file.
- Build correctness depends heavily on binding fidelity: this `.def` is only safe if exported names and parameter order stay synchronized with the C implementation.
