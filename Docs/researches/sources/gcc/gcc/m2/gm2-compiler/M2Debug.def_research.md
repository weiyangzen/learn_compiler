# Research: sources/gcc/gcc/m2/gm2-compiler/M2Debug.def

## Purpose
This module provides very small debugging hooks for assertions and conditional debug output inside the compiler.

## Important APIs/Data Structures
The entire API is `Assert(q: BOOLEAN)` and `WriteDebug(a: ARRAY OF CHAR)`. No public state is exposed.

## Control Flow
`Assert` is a fail-fast guard used when an invariant must hold, while `WriteDebug` emits a string only when debugging mode is enabled in the hidden implementation. Callers can therefore sprinkle low-cost debug instrumentation without importing a larger logging framework.

## Dependencies
There are no explicit imports.

## Integration Points
This module is a utility dependency for internal compiler debugging and sanity checking. It likely appears in implementation modules that need lightweight invariant enforcement.

## Risks
The interface is intentionally simple, so its main risk is uneven usage: too many assertions can make fault recovery impossible, while too few make latent corruption harder to diagnose. Hidden global debug mode also means behavior depends on out-of-band configuration.

## Test/Build Signals
Signals include assertions halting on violated invariants and `WriteDebug` staying silent when debug mode is off. Build regressions are low risk because the signatures are simple and stable.
