# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/queue.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Queue`. Defines imperative FIFO queues with mutation, iteration, transfer, and inspection operations. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 1 type declarations, 14 values, 0 externals, 1 exceptions, and 0 module/module-type declarations.
- Key declared types: `'a t`.
- Key callable entry points: `create`, `add`, `push`, `take`, `pop`, `peek`, `top`, `clear`, `copy`, and `is_empty`.
- Exceptions surfaced directly by the interface: `Empty`.

## Control Flow
Callers enqueue values, inspect or dequeue from the head, and optionally iterate/transfer while preserving FIFO order inside a mutable queue cell structure.

## Dependencies
- signature-visible dependencies stay mostly within core builtin/stdlib types. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with work queues, BFS-style algorithms, schedulers, and buffering code that requires FIFO semantics.

## Risks
Mutation ordering, empty-queue partial operations, and aliasing through shared queue references are the main risks.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Queue` signature for the `4.05` directory.
- Surface metrics for regression spotting: 1 type declarations, 14 values, 0 externals, 1 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
