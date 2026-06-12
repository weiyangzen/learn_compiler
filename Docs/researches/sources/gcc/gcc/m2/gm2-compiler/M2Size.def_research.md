# Research: sources/gcc/gcc/m2/gm2-compiler/M2Size.def

## Purpose
`M2Size` publishes the compiler symbol representing the standard `SIZE` function and the routine that creates it. It is a very small registration module for a pervasive builtin.

## Important APIs/data structures
The exposed state is the global `Size: CARDINAL` symbol handle. `MakeSize` creates and declares the standard function.

## Control flow
Initialization code calls `MakeSize` once so later parsing and semantic analysis can resolve references to `SIZE` through the `Size` symbol handle. After that, consumers read the published symbol id rather than reconstructing it.

## Dependencies
No imports are exposed, but the module clearly depends on symbol-table construction and builtin-registration infrastructure.

## Integration points
It integrates with language initialization, builtin lookup, and any expression/type checker that recognizes `SIZE` specially.

## Risks
As with other exported symbol globals, the main risk is initialization order. Any consumer that reads `Size` before `MakeSize` runs will observe an invalid or uninitialized symbol id.

## Test/build signals
The interface is tiny but clear: one creation routine and one published symbol. A useful signal is successful recognition of the standard `SIZE` function in semantic analysis after builtin initialization.
