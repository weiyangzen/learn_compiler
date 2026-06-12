# Research: sources/bison/src/ielr.h

## Purpose
This header declares the main interface for Bison's IELR and canonical LR state-refinement phase. It documents the preconditions on the existing LR(0) automaton and the postcondition that `states` may be replaced by a larger refined automaton implementing the requested LR mode.

## Important APIs/Data Structures
The main API is `ielr()`. A second exported helper, `ielr_item_has_lookahead()`, answers whether a particular kernel item in a state can see a specific lookahead, given predecessor tables and cached item lookahead sets. The header pulls in `bitset.h` and `state.h` because callers need those types for the helper.

## Control Flow
The header itself has no dynamic logic. Its documentation is important because `ielr()` is not a pure computation: it mutates global automaton arrays and may increase `nstates`.

## Dependencies
It depends directly on `bitset.h` and `state.h`. The pre/postcondition comments also reference global state from the grammar and parser-construction layers.

## Integration Points
`main.c` uses `ielr()` as the bridge from raw LR(0) states to the requested LR family variant. Annotation and inadequacy code can use `ielr_item_has_lookahead()` to query propagated lookahead reachability without reimplementing the recursion.

## Risks
The exported helper exposes an internal-style API with many parameters and ownership assumptions, so it is easy to misuse outside the intended annotation code path. The global-state mutation performed by `ielr()` means callers must respect the phase ordering described in the comments.

## Test/Build Signals
`local.mk` includes this header with the IELR implementation. Validation is primarily integration-level: grammars that require non-LALR precision should force `ielr()` to split states and still produce coherent tables and conflict diagnostics.
