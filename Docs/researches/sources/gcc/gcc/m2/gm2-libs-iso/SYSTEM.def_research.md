# Research: sources/gcc/gcc/m2/gm2-libs-iso/SYSTEM.def

## Purpose
`SYSTEM` exists to gives access to system programming facilities that are probably non portable.

## Important APIs/data structures
- qualified export surface includes BITSPERLOC, LOCSPERWORD, LOC, BYTE, WORD, ADDRESS, CSIZE_T, CSSIZE_T, ....
- Type layer: `LOC, ADDRESS, WORD, BYTE`.
- Constant surface: `BITSPERLOC, LOCSPERWORD, LOCSPERBYTE`.
- Procedure/API entry points: `ADDADR`, `SUBADR`, `DIFADR`, `MAKEADR`, `ADR`, `ROTATE`, `SHIFT`, `CAST`, ....
- Source comments highlight: `DIFADR` Returns the difference between addresses (addr1 - addr2), or may raise an exception if the arguments are invalid or address space is non-contiguous.; `ADR` Returns the address of variable v.; `THROW` THROW is a GNU extension and was not part of the PIM or ISO standards. It throws an exception which will be caught by the EXCEPT block (assuming it exists). This is a compiler builtin function which interfaces to the GCC exception handling runtime system. GCC uses the term throw, hence the naming distinction between the GCC builtin and the Modula-2 runtime library procedure Raise. The later library procedure Raise will call SYSTEM.THROW after performing various housekeeping activities.; `TBITSIZE` Returns the minimum number of bits necessary to represent <type>. This procedure function is only useful for determining the number of bits used for any type field within a packed RECORD. It is not particularly useful elsewhere since <type> might be optimized for speed, for example a BOOLEAN could occupy a WORD..

## Control flow
- The interface is organized in source order around `ADDADR, SUBADR, DIFADR, MAKEADR, ADR, ROTATE, SHIFT, CAST, TSIZE, THROW, ...`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `DIFADR, ADR, THROW, TBITSIZE` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `SYSTEM` is near the bottom of the stack; other modules use it to reach storage, builtins, or linker/runtime services that ordinary library code should not reimplement.
- External code binds to the interface through `ADDADR, SUBADR, DIFADR, MAKEADR, ADR, ROTATE, SHIFT, CAST, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- The interface exposes low-level or stateful operations, so misuse can corrupt process state, scheduling, memory, or termination behavior rather than fail locally.
- Opaque or underspecified types such as `LOC, ADDRESS, WORD, BYTE` make correct ownership and lifetime rules dependent on external documentation or the implementation body.
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The header identifies this as standards-derived API surface, which is a strong build signal that compatibility testing against ISO Modula-2 behavior matters.
- A basic regression harness would at minimum compile a client that imports `SYSTEM` and touches representative entry points such as `ADDADR, SUBADR, DIFADR, MAKEADR, ADR, ...`.
- The presence of low-level attributes, signal hooks, or raw addresses suggests cross-target build and runtime smoke tests are more valuable than pure syntax checks.
