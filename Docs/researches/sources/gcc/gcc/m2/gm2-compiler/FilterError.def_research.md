# Research: sources/gcc/gcc/m2/gm2-compiler/FilterError.def

## Purpose
This module defines a small filter structure used to record and query `(symbol, token)` pairs that have already triggered an error condition.

## Important APIs/Data Structures
`Filter` is an opaque handle. The API is minimal: `Init` creates an empty filter, `AddSymError` records a pair, `IsSymError` queries membership, and `Kill` destroys the structure.

## Control Flow
Callers create a filter at the beginning of a checking phase, add symbol/token pairs as diagnostics are emitted, query before reporting repeated failures, and destroy the filter when the phase ends. The membership API indicates the module is intended for deduplication rather than general storage.

## Dependencies
The interface has no explicit imports, which makes it easy to thread through other semantic modules.

## Integration Points
It fits naturally into semantic checks that may revisit the same symbol through multiple walks or recursive dependencies. By keying on both symbol and token, it can suppress duplicates while still allowing the same symbol to be diagnosed at a distinct source location.

## Risks
Because both key fields are numeric, correctness depends on stable symbol and token identities across the period in which the filter is used. The comments mention a "filter tree," so there may also be performance or balancing assumptions hidden in the implementation.

## Test/Build Signals
The main validation signal is deduplication behavior: a recorded pair must be recognized exactly once, while different tokens for the same symbol should remain distinguishable. Build failures are likely to be straightforward unresolved-handle or unresolved-procedure issues.
