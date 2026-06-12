# Research: sources/gcc/gcc/m2/gm2-gcc/m2decl.h

## Purpose
`m2decl.h` publishes the C/C++ interface for gm2 declaration construction. It is the direct include-level contract for code that needs to create GCC `DECL` nodes and supporting literals.

## Important APIs/data structures
- Variable/constant APIs: `m2decl_DeclareKnownVariable`, `m2decl_DeclareKnownConstant`.
- Function-assembly APIs: `m2decl_BuildStartFunctionDeclaration`, `m2decl_BuildParameterDeclaration`, `m2decl_BuildEndFunctionDeclaration`.
- Literal helpers: `BuildStringConstant`, `BuildCStringConstant`, `BuildStringConstantType`, `BuildIntegerConstant`, `BuildConstLiteralNumber`, `BuildPtrToTypeString`.
- Miscellaneous helpers: constructor declaration, bit-width queries, and `m2decl_GetDeclContext`.
- The header follows the directory-wide `EXTERN` linkage macro convention.

## Control flow
- No runtime logic is present.
- The API shape implies staged declaration assembly and direct literal construction rather than opaque builder objects.

## Dependencies
- Relies on GCC `tree` and `location_t` definitions from including translation units.
- Mirrors the implementation in `m2decl.cc` and the Modula-2 surface in `m2decl.def`.

## Integration points
- Included anywhere the front end needs to synthesize variables, parameters, or functions.
- Used heavily by `m2except.cc` to declare runtime helper functions.
- Forms the C-side binding peer for `m2decl.def`.

## Risks
- The header exports `m2decl_DeclareM2linkStaticInitialization` and `m2decl_DeclareM2linkForcedModuleInitOrder`, but the implementation in `m2decl.cc` is disabled with `#if 0`.
- Because the interface is stateful but the state is hidden in `m2decl.cc`, callers must know the correct start/add/end sequencing externally.

## Test/build signals
- No tests live in the header.
- Build success depends on exact consistency with both `m2decl.cc` and `m2decl.def`; interface drift here would surface as link errors or binder mismatches rather than localized unit-test failures.
