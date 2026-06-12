# Research: sources/gcc/gcc/m2/gm2-libs/DynamicStrings.def

## Purpose
`DynamicStrings` exists to a dynamic string type and procedures.

## Important APIs/data structures
- qualified export surface includes String, InitString, KillString, Fin, InitStringCharStar, InitStringChar, Index, RIndex, ....
- Type layer: `String`.
- Procedure/API entry points: `InitString`, `KillString`, `Fin`, `InitStringCharStar`, `InitStringChar`, `Mark`, `Length`, `ConCat`, ....
- Source comments highlight: `InitString` KillString - frees String, s, and its contents. NIL is returned.; `KillString` Fin - finishes with a string, it calls KillString with, s. The purpose of the procedure is to provide a short cut to calling KillString and then testing the return result.; `Fin` InitStringCharStar - initializes and returns a String to contain the C string.; `InitStringCharStar` InitStringChar - initializes and returns a String to contain the single character, ch..

## Control flow
- The interface is organized in source order around `InitString, KillString, Fin, InitStringCharStar, InitStringChar, Mark, Length, ConCat, ConCatChar, Assign, ...`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `InitString, KillString, Fin, InitStringCharStar, InitStringChar, Mark, ...` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `SYSTEM (ADDRESS)`.
- Placement under `gm2-libs` suggests it is a general GNU Modula-2 support module used outside the strict ISO compatibility layer.

## Integration points
- `DynamicStrings` is typically consumed as a utility layer for argument handling, string/data conversion, random values, or environment access.
- Its integration edges are visible in the imported types and modules: `SYSTEM (ADDRESS)`.
- External code binds to the interface through `InitString, KillString, Fin, InitStringCharStar, InitStringChar, Mark, Length, ConCat, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Conversion and string/argument utilities are sensitive to bounds, encoding assumptions, and caller-provided buffer sizes.
- Opaque or underspecified types such as `String` make correct ownership and lifetime rules dependent on external documentation or the implementation body.
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `DynamicStrings` and touches representative entry points such as `InitString, KillString, Fin, InitStringCharStar, InitStringChar, ...`.
- The presence of low-level attributes, signal hooks, or raw addresses suggests cross-target build and runtime smoke tests are more valuable than pure syntax checks.
