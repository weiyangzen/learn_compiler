# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/buffer.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Buffer`. Defines extensible string-buffer construction with incremental append and formatting-oriented helpers. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 1 type declarations, 19 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: `t`.
- Key callable entry points: `create`, `contents`, `to_bytes`, `sub`, `blit`, `nth`, `length`, `clear`, `reset`, and `add_char`.

## Control Flow
Callers create a buffer, append fragments over time, optionally render formatted content into it, and finally extract or reset the accumulated bytes/string payload.

## Dependencies
- signature-visible dependencies stay mostly within core builtin/stdlib types. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with `Format`, string/bytes conversion code, parsers, and emitters that need amortized append performance.

## Risks
Risk comes from unbounded growth, accidental reuse/reset ordering bugs, and assumptions about encoding when mixing bytes and strings.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Buffer` signature for the `4.05` directory.
- Surface metrics for regression spotting: 1 type declarations, 19 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
