# Research: sources/gcc/gcc/m2/gm2-libs-iso/RTco.def

## Purpose
`RTco` exists to minimal access to thread primitives.

## Important APIs/data structures
- Procedure/API entry points: `init`, `initThread`, `initSemaphore`, `wait`, `signal`, `transfer`, `waitThread`, `signalThread`, ....
- Source comments highlight: `currentThread` currentInterruptLevel returns the interrupt level of the current thread.; `currentInterruptLevel` turninterrupts returns the old interrupt level and assigns the interrupt level to newLevel.; `turnInterrupts` select access to the select system call which will be thread safe. This is typically called from the idle process to wait for an interrupt..

## Control flow
- The interface is organized in source order around `init, initThread, initSemaphore, wait, signal, transfer, waitThread, signalThread, currentThread, currentInterruptLevel, ...`.
- The procedure families describe a runtime lifecycle rather than executable code in this file: construct state, transition it through scheduling or attachment operations, then query or tear it down.
- Commented routines such as `currentThread, currentInterruptLevel, turnInterrupts` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `RTentity, SYSTEM (ADDRESS)`.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `RTco` is intended to be imported by peer modules that need the contract declared here without depending on implementation details.
- Its integration edges are visible in the imported types and modules: `RTentity, SYSTEM (ADDRESS)`.
- External code binds to the interface through `init, initThread, initSemaphore, wait, signal, transfer, waitThread, signalThread, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `RTco` and touches representative entry points such as `init, initThread, initSemaphore, wait, signal, ...`.
- The presence of low-level attributes, signal hooks, or raw addresses suggests cross-target build and runtime smoke tests are more valuable than pure syntax checks.
