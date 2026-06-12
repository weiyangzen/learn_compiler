# Research: sources/gcc/gcc/m2/gm2-compiler/M2Scaffold.def

## Purpose
`M2Scaffold` manages runtime scaffold entities for compiled Modula-2 programs and libraries. It exposes the symbols and helper procedures used to declare main/init/fini support and to iterate through module initialization/finalization order.

## Important APIs/data structures
The module-global variables `ctorArray`, `linkFunction`, `finiFunction`, `initFunction`, and `mainFunction` are the key exposed handles. The API includes `DeclareScaffold`, `DeclareArgEnvParams`, `PopulateCtorArray`, `ForeachModuleCallInit`, and `ForeachModuleCallFinish`.

## Control flow
The likely sequence is: declare scaffold symbols, declare common runtime parameters for entry points, populate constructor arrays if needed for linker retention, then emit ordered initialization and finalization calls across the application universe. The comments explicitly require an ordered module list for the foreach calls.

## Dependencies
There are no explicit imports, but the interface clearly depends on the symbol table, module-universe ordering, runtime naming conventions, and option state controlling scaffold generation.

## Integration points
This module ties option handling, module dependency ordering, and code generation together. It is especially relevant for executable entry-point generation, shared-library scaffolds, and module constructor retention.

## Risks
Ordering is the key risk. If module lists are incomplete or unordered, init/fini behavior becomes incorrect. The exported global symbol ids also make the scaffold state vulnerable to accidental reuse or late mutation.

## Test/build signals
The interface advertises the expected lifecycle directly: declare, populate, call init, call finish. Validation should focus on correct symbol creation and deterministic module init/fini ordering under static and dynamic scaffold modes.
