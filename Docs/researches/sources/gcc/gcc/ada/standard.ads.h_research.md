# Research: sources/gcc/gcc/ada/standard.ads.h

## Purpose
This header mirrors Ada package `Standard` for C consumers. It gives the GNAT runtime and generated glue code a canonical mapping for Ada scalar and string-related predefined types.

## Important APIs/data structures
- Defines C typedefs for Ada booleans, signed/unsigned fixed-width integers, floating types, character families, string pointer aliases, and `duration`.
- Exposes `true`/`false` macros when the host headers have not already done so.
- There are no functions; the header is purely a type contract.

## Control flow
- There is no runtime control flow. The only logic is preprocessor guarding around the include guard and boolean macros.

## Dependencies
- Only depends on `<stdint.h>` for exact-width integer types.
- The declarations must stay aligned with Ada's predefined `Standard` view.

## Integration points
- Consumed by C code that interoperates with Ada predefined types.
- Acts as a generated/manual bridge layer similar to other Ada package headers in this tree.

## Risks
- Any mismatch with the Ada-side definition of `Standard` would create ABI and semantic inconsistencies at every C/Ada boundary.
- Some aliases use host C base types like `long` and `long double`, so portability relies on GNAT's surrounding assumptions remaining correct for each target ABI.

## Test/build signals
- The file is a header-only contract, so build validation is indirect: compile success for runtime and generated interface code.
- Its narrow dependency surface reduces build fragility, but ABI drift would only show up when mixed Ada/C code is compiled or linked.
