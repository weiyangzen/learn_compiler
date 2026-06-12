# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.06/callback.mli

## Purpose
This file is the OCaml 4.06 stdcompat signature snapshot for `Callback`. Defines hooks used when OCaml code is called from foreign code and needs named function/value lookup. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 0 type declarations, 2 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: none beyond builtins are introduced directly in this signature.
- Key callable entry points: `register` and `register_exception`.

## Control Flow
Foreign code resolves named OCaml closures/values through this interface, then invokes them across the runtime boundary under the host embedding strategy.

## Dependencies
- signature-visible dependencies stay mostly within core builtin/stdlib types. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with C stubs and embedding runtimes that need stable names for OCaml values or functions.

## Risks
Errors at the FFI boundary can crash the process or violate runtime invariants if named callbacks are missing or mis-typed.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Callback` signature for the `4.06` directory.
- Surface metrics for regression spotting: 0 type declarations, 2 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
