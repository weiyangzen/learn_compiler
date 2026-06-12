# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/bytesLabels.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `BytesLabels`. Provides the labeled-argument `Bytes` surface so indexed and bulk operations read more explicitly at call sites. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 1 type declarations, 43 values, 8 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: `t`.
- Key callable entry points: `make`, `init`, `empty`, `copy`, `of_string`, `to_string`, `sub`, `sub_string`, `extend`, and `fill`.

## Control Flow
The same mutation and slicing flow as `Bytes` is present, but labeled arguments reduce ambiguity in offset/length-heavy code paths.

## Dependencies
- signature-visible module references: `Bytes`. runtime primitives: `%bytes_length`, `%bytes_safe_get`, `%bytes_safe_set`, `caml_create_bytes`, `%bytes_unsafe_get`, and `%bytes_unsafe_set`. deprecation markers present: 4. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates where mutable byte buffers are heavily sliced or blitted and label clarity reduces call-site mistakes.

## Risks
The same mutability and slicing hazards as `Bytes` apply, though labels reduce but do not eliminate argument-order mistakes.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `BytesLabels` signature for the `4.05` directory.
- Surface metrics for regression spotting: 1 type declarations, 43 values, 8 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: externals present, deprecations present, and no nested functor/module abstractions exposed.
