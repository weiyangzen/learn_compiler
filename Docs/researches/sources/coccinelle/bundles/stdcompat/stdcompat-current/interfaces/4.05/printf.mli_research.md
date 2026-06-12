# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/printf.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Printf`. Defines typed printf-style formatting combinators for strings, buffers, channels, and continuations. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 0 type declarations, 11 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: none beyond builtins are introduced directly in this signature.
- Key callable entry points: `fprintf`, `printf`, `eprintf`, `sprintf`, `bprintf`, `ifprintf`, `kfprintf`, `ikfprintf`, `ksprintf`, and `kbprintf`.

## Control Flow
Formatting control starts from a typed format string, streams arguments through the formatter/channel/buffer target, and may continue into continuation-based post-processing.

## Dependencies
- signature-visible module references: `Buffer`. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with `Format`, channels, buffers, logging, diagnostics, and any API designed around typed format strings.

## Risks
Typed formats catch many errors, but continuation-based variants and target-specific flushing/buffering rules still create integration pitfalls.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Printf` signature for the `4.05` directory.
- Surface metrics for regression spotting: 0 type declarations, 11 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
