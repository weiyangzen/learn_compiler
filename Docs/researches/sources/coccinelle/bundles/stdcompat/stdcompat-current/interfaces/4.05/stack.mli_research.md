# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/stack.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Stack`. Defines imperative LIFO stacks with push/pop/peek, copying, and iteration. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 1 type declarations, 10 values, 0 externals, 1 exceptions, and 0 module/module-type declarations.
- Key declared types: `'a t`.
- Key callable entry points: `create`, `push`, `pop`, `top`, `clear`, `copy`, `is_empty`, `length`, `iter`, and `fold`.
- Exceptions surfaced directly by the interface: `Empty`.

## Control Flow
The stack API is mutation-oriented: push values, inspect or pop the top, and iterate/fold over the current LIFO contents.

## Dependencies
- signature-visible dependencies stay mostly within core builtin/stdlib types. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with DFS-style traversals, parser/interpreter evaluation stacks, and temporary LIFO buffering.

## Risks
Partial operations on empty stacks and aliasing through shared mutable stacks are the main correctness issues.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Stack` signature for the `4.05` directory.
- Surface metrics for regression spotting: 1 type declarations, 10 values, 0 externals, 1 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
