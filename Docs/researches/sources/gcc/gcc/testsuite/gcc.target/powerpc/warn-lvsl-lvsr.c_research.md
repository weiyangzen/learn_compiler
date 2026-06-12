# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/warn-lvsl-lvsr.c

## Purpose
- This is a diagnostics contract test: success means the frontend/backend combination emits the expected warning text for a target-specific construct.
- Local test commentary indicates intent such as: `Test for deprecation messages on use of lvsl and lvsr for little endian.`.

## Important APIs/Data Structures
- Uses Altivec/VSX vector types and overloaded intrinsics from `altivec.h`; these types are the main data model the test feeds into the backend.
- Defined functions/macros exposed to the test harness include `foo`.
- Important vector data shapes mentioned directly in the file: `vector unsigned char`.

## Control Flow
- The source is intentionally small: one or a few functions form a straight-line probe that gives the backend a stable lowering opportunity to analyze.

## Dependencies
- Depends on the PowerPC backend, DejaGnu target selectors, and the target options embedded in `dg-options`/`dg-require-effective-target` directives.
- Direct source dependencies are `altivec.h`.
- Compilation options are part of the dependency surface: `dg-options "-O0 -Wdeprecated"`.

## Integration Points
- Integrates directly with GCC PowerPC builtin lowering and vector type handling through `altivec.h` overload resolution.
- The file directly composes with sibling test fixtures via `altivec.h`.

## Risks
- Diagnostic wording drift can break the test even when the compiler still warns in the right conceptual place.

## Test/Build Signals
- The critical build signal is diagnostic matching rather than successful execution or instruction shape.
- Expected diagnostics are part of the pass condition: `dg-warning "'vec_lvsl' is deprecated for little endian; use assignment for unaligned loads and stores"`; `dg-warning "'vec_lvsr' is deprecated for little endian; use assignment for unaligned loads and stores"`.
