# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.06/bytes.mli

## Purpose
This file is the OCaml 4.06 stdcompat signature snapshot for `Bytes`. Defines mutable byte-sequence operations, conversions, searching, and bulk mutation for binary/text buffers. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 1 type declarations, 43 values, 8 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: `t`.
- Key callable entry points: `make`, `init`, `empty`, `copy`, `of_string`, `to_string`, `sub`, `sub_string`, `extend`, and `fill`.

## Control Flow
The API supports allocate/create, point mutation, slicing/blitting, and conversion to or from immutable strings as data moves through binary or text processing paths.

## Dependencies
- signature-visible module references: `Bytes`. runtime primitives: `%bytes_length`, `%bytes_safe_get`, `%bytes_safe_set`, `caml_create_bytes`, `%bytes_unsafe_get`, and `%bytes_unsafe_set`. deprecation markers present: 4. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with I/O, marshaling, lexing/parsing front ends, and any code path that needs mutable binary/text staging buffers.

## Risks
Mutation-heavy code can corrupt shared assumptions; offset/length mistakes and string/bytes conversion boundaries are the main hazards.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Bytes` signature for the `4.06` directory.
- Surface metrics for regression spotting: 1 type declarations, 43 values, 8 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: externals present, deprecations present, and no nested functor/module abstractions exposed.
