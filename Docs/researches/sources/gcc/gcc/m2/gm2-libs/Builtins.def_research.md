# Research: sources/gcc/gcc/m2/gm2-libs/Builtins.def

## Purpose
`Builtins` exists to access to all built-in functions.

## Important APIs/data structures
- Procedure/API entry points: `__BUILTIN__`, `__BUILTIN__`, `__BUILTIN__`, `__BUILTIN__`, `__BUILTIN__`, `__BUILTIN__`, `__BUILTIN__`, `__BUILTIN__`, ....
- Source comments highlight: `__BUILTIN__` Complex arithmetic intrincic procedure functions.; `__BUILTIN__` memory and string intrincic procedure functions; `__BUILTIN__` longjmp - this GCC builtin restricts the val to always 1.; `__BUILTIN__` frame_address - returns the address of the frame. The current frame is obtained if level is 0, the next level up if level is 1 etc..

## Control flow
- The interface is organized in source order around `__BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, ...`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `__BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `SYSTEM (ADDRESS)`.
- Placement under `gm2-libs` suggests it is a general GNU Modula-2 support module used outside the strict ISO compatibility layer.

## Integration points
- `Builtins` is near the bottom of the stack; other modules use it to reach storage, builtins, or linker/runtime services that ordinary library code should not reimplement.
- Its integration edges are visible in the imported types and modules: `SYSTEM (ADDRESS)`.
- External code binds to the interface through `__BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- The interface exposes low-level or stateful operations, so misuse can corrupt process state, scheduling, memory, or termination behavior rather than fail locally.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `Builtins` and touches representative entry points such as `__BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, __BUILTIN__, ...`.
- The presence of low-level attributes, signal hooks, or raw addresses suggests cross-target build and runtime smoke tests are more valuable than pure syntax checks.
