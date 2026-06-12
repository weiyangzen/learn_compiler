# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/oo.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Oo`. Defines object-system support functions for method labels, identifiers, and runtime class/object bookkeeping. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 0 type declarations, 3 values, 1 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: none beyond builtins are introduced directly in this signature.
- Key callable entry points: `copy`, `new_method`, `public_method_label`, and `id`.

## Control Flow
The object runtime uses these helpers to map method names to labels, allocate identifiers, and manage tables/metadata behind OCaml object dispatch.

## Dependencies
- signature-visible module references: `CamlinternalOO`. runtime primitives: `%field1`. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with compiled object code and runtime method dispatch rather than with ordinary functional modules.

## Risks
Object-runtime identifiers and method-label plumbing are specialized; misuse tends to surface as fragile runtime dispatch bugs.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Oo` signature for the `4.05` directory.
- Surface metrics for regression spotting: 0 type declarations, 3 values, 1 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: externals present, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
