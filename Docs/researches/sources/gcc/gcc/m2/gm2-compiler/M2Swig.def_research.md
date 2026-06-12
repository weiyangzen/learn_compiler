# Research: sources/gcc/gcc/m2/gm2-compiler/M2Swig.def

## Purpose
`M2Swig` provides the front-end hook for generating a SWIG interface file from a symbol entry point. It is a specialized code-generation/export module.

## Important APIs/data structures
The interface is intentionally minimal: `GenerateSwigFile(sym: CARDINAL)`. The only public data is the input symbol id identifying the module or entity to export.

## Control flow
Once the relevant symbol graph is available, a caller invokes `GenerateSwigFile` on the top-level symbol to emit the interface. The absence of additional configuration in the interface suggests that policy and filenames are controlled elsewhere, likely by global options.

## Dependencies
There are no imports in the definition, but the module clearly depends on the symbol table, output generation, and option state enabling SWIG generation.

## Integration points
This module integrates with option parsing (`GenerateSwig`-style flags), symbol-building completion, and output-file management.

## Risks
A single-symbol entry point keeps the interface simple but concentrates responsibility in the implementation: it must walk exports, types, and dependencies correctly from that root. If called before symbol graphs are complete, output could be partial or invalid.

## Test/build signals
The major signal is the existence of a dedicated export hook rather than mixing SWIG generation into general code generation. Validation should focus on reproducible interface-file generation from completed module symbols.
