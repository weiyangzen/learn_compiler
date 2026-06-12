# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/list.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `List`. Defines persistent list construction, traversal, search, association-list, and sorting helpers. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 0 type declarations, 51 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: none beyond builtins are introduced directly in this signature.
- Key callable entry points: `length`, `compare_lengths`, `compare_length_with`, `cons`, `hd`, `tl`, `nth`, `nth_opt`, `rev`, and `append`.

## Control Flow
The API is structurally recursive: callers build lists by cons/append, then consume them with maps, folds, filters, zips, or sort/association helpers.

## Dependencies
- signature-visible dependencies stay mostly within core builtin/stdlib types. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates everywhere as the default persistent sequence representation, especially in ASTs, environments, and higher-order utility code.

## Risks
Most risks are performance-related on large inputs (allocation, recursion depth) and misuse of partial functions on empty lists.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `List` signature for the `4.05` directory.
- Surface metrics for regression spotting: 0 type declarations, 51 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
