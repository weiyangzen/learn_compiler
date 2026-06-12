# Research: sources/gcc/gcc/m2/gm2-libs-iso/Processes.def

## Purpose
`Processes` exists to allows concurrent algorithms to be expressed using processes. A process is a unit of a program that has the potential to run in parallel with other processes.

## Important APIs/data structures
- Type layer: `ProcessId, Parameter, Body, Urgency, Sources, ProcessesExceptions`.
- Procedure/API entry points: `Create`, `Start`, `StopMe`, `SuspendMe`, `Activate`, `SuspendMeAndActivate`, `Switch`, `Wait`, ....
- Source comments highlight: `StopMe` Terminates the calling process. The process must not be associated with a source of events.; `SuspendMe` Causes the calling process to enter the passive state. The procedure only returns when the calling process is again activated by another process.; `Activate` Causes the process identified by procId to enter the ready state, and thus to become eligible to run again.; `SuspendMeAndActivate` Executes an atomic sequence of SuspendMe() and Activate(procId)..

## Control flow
- The interface is organized in source order around `Create, Start, StopMe, SuspendMe, Activate, SuspendMeAndActivate, Switch, Wait, Attach, Detach, ...`.
- The procedure families describe a runtime lifecycle rather than executable code in this file: construct state, transition it through scheduling or attachment operations, then query or tear it down.
- Commented routines such as `StopMe, SuspendMe, Activate, SuspendMeAndActivate, Wait, Attach, ...` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `SYSTEM`.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `Processes` integrates with the runtime/scheduler layer, so downstream code depends on it for process state, timing, termination, or signal-facing hooks.
- Its integration edges are visible in the imported types and modules: `SYSTEM`.
- External code binds to the interface through `Create, Start, StopMe, SuspendMe, Activate, SuspendMeAndActivate, Switch, Wait, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- The interface exposes low-level or stateful operations, so misuse can corrupt process state, scheduling, memory, or termination behavior rather than fail locally.
- Opaque or underspecified types such as `ProcessId, Parameter, Body, Urgency, Sources, ProcessesExceptions` make correct ownership and lifetime rules dependent on external documentation or the implementation body.

## Test/build signals
- The header identifies this as standards-derived API surface, which is a strong build signal that compatibility testing against ISO Modula-2 behavior matters.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `Processes` and touches representative entry points such as `Create, Start, StopMe, SuspendMe, Activate, ...`.
- The presence of low-level attributes, signal hooks, or raw addresses suggests cross-target build and runtime smoke tests are more valuable than pure syntax checks.
