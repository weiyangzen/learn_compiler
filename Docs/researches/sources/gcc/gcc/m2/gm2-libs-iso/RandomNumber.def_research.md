# Research: sources/gcc/gcc/m2/gm2-libs-iso/RandomNumber.def

## Purpose
`RandomNumber` exists to title : Random Author : Gaius Mulley System : GNU Modula-2 Date : Wed Nov 26 15:38:01 2012 Revision : $Version$ Description: provides primitives for obtaining random numbers on pervasive data types.

## Important APIs/data structures
- qualified export surface includes Randomize, RandomInit, RandomBytes, RandomCard, RandomShortCard, RandomLongCard, RandomInt, RandomShortInt, ....
- Procedure/API entry points: `Randomize`, `RandomInit`, `RandomBytes`, `RandomInt`, `RandomShortInt`, `RandomLongInt`, `RandomShortCard`, `RandomCard`, ....
- Source comments highlight: `Randomize` RandomInit - initialize the random number generator with value, seed.; `RandomInit` RandomBytes - fills in an array with random values.; `RandomBytes` RandomInt - return an INTEGER in the range [low .. high].; `RandomInt` RandomShortInt - return an SHORTINT in the range [low..high]..

## Control flow
- The interface is organized in source order around `Randomize, RandomInit, RandomBytes, RandomInt, RandomShortInt, RandomLongInt, RandomShortCard, RandomCard, RandomLongCard, RandomReal, ...`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `Randomize, RandomInit, RandomBytes, RandomInt, RandomShortInt, RandomLongInt, ...` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `SYSTEM (BYTE)`.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `RandomNumber` is typically consumed as a utility layer for argument handling, string/data conversion, random values, or environment access.
- Its integration edges are visible in the imported types and modules: `SYSTEM (BYTE)`.
- External code binds to the interface through `Randomize, RandomInit, RandomBytes, RandomInt, RandomShortInt, RandomLongInt, RandomShortCard, RandomCard, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Conversion and string/argument utilities are sensitive to bounds, encoding assumptions, and caller-provided buffer sizes.
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `RandomNumber` and touches representative entry points such as `Randomize, RandomInit, RandomBytes, RandomInt, RandomShortInt, ...`.
