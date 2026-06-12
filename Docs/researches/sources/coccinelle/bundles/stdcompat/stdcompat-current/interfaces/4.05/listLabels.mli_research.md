# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/listLabels.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `ListLabels`. Provides the labeled-argument `List` API so higher-order traversal and fold calls are more self-describing. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 0 type declarations, 51 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: none beyond builtins are introduced directly in this signature.
- Key callable entry points: `length`, `hd`, `compare_lengths`, `compare_length_with`, `cons`, `tl`, `nth`, `nth_opt`, `rev`, and `append`.

## Control Flow
The operational model is identical to `List`, but named arguments make accumulator/function/list roles explicit in higher-order traversals.

## Dependencies
- signature-visible dependencies stay mostly within core builtin/stdlib types. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with codebases that standardize on labeled higher-order calls for readability while still using ordinary lists.

## Risks
Risks mirror `List`: recursion depth, allocation, and partial functions remain concerns despite improved call-site readability.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `ListLabels` signature for the `4.05` directory.
- Surface metrics for regression spotting: 0 type declarations, 51 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
