# Research: sources/gcc/gcc/m2/gm2-libs-iso/Semaphores.def

## Purpose
`Semaphores` exists to provides mutual exclusion facilities for use by processes.

## Important APIs/data structures
- Type layer: `SEMAPHORE, continue`.
- Procedure/API entry points: `Create`, `Destroy`, `Claim`, `Release`, `CondClaim`.
- Source comments highlight: `Destroy` Recovers the resources used to implement the semaphore s, provided that no process is waiting for s to become free.; `Claim` If the count associated with the semaphore s is non-zero, decrements this count and allows the calling process to continue; otherwise suspends the calling process until s is released.; `Release` If there are any processes waiting on the semaphore s, allows one of them to enter the ready state; otherwise increments the count associated with s.; `CondClaim` Returns FALSE if the call Claim(s) would cause the calling process to be suspended; in this case the count associated with s is not changed. Otherwise returns TRUE and the associated count is decremented..

## Control flow
- The interface is organized in source order around `Create, Destroy, Claim, Release, CondClaim`.
- The procedure families describe a runtime lifecycle rather than executable code in this file: construct state, transition it through scheduling or attachment operations, then query or tear it down.
- Commented routines such as `Destroy, Claim, Release, CondClaim` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `Semaphores` integrates with the runtime/scheduler layer, so downstream code depends on it for process state, timing, termination, or signal-facing hooks.
- External code binds to the interface through `Create, Destroy, Claim, Release, CondClaim` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- The interface exposes low-level or stateful operations, so misuse can corrupt process state, scheduling, memory, or termination behavior rather than fail locally.
- Opaque or underspecified types such as `SEMAPHORE` make correct ownership and lifetime rules dependent on external documentation or the implementation body.
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The header identifies this as standards-derived API surface, which is a strong build signal that compatibility testing against ISO Modula-2 behavior matters.
- A basic regression harness would at minimum compile a client that imports `Semaphores` and touches representative entry points such as `Create, Destroy, Claim, Release, CondClaim`.
