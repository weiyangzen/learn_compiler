# Research: sources/gcc/gcc/m2/gm2-libs/COROUTINES.def

## Purpose
`COROUTINES` exists to an ISO compatible module priority range.

## Important APIs/data structures
- Type layer: `INTERRUPTSOURCE, PROTECTION`.
- Constant surface: `UnassignedPriority`.

## Control flow
- This definition module is declarative. Its only control structure is the ordering of type, constant, and procedure declarations that an implementation module must honor.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs` suggests it is a general GNU Modula-2 support module used outside the strict ISO compatibility layer.

## Integration points
- `COROUTINES` integrates with the runtime/scheduler layer, so downstream code depends on it for process state, timing, termination, or signal-facing hooks.

## Risks
- The interface exposes low-level or stateful operations, so misuse can corrupt process state, scheduling, memory, or termination behavior rather than fail locally.
- Opaque or underspecified types such as `INTERRUPTSOURCE, PROTECTION` make correct ownership and lifetime rules dependent on external documentation or the implementation body.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
