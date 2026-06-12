# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/digest.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Digest`. Defines digest computation APIs for strings, substrings, channels, and filesystem content, along with digest formatting. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 1 type declarations, 11 values, 1 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: `t`.
- Key callable entry points: `compare`, `equal`, `string`, `bytes`, `substring`, `subbytes`, `file`, `output`, `input`, and `to_hex`.

## Control Flow
Control flow is input-source driven: choose a string/subrange/channel/file source, compute the digest, then compare or format it for storage or display.

## Dependencies
- signature-visible dependencies stay mostly within core builtin/stdlib types. runtime primitives: `caml_md5_chan`. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with cache keys, artifact verification, and content-addressing or change-detection code.

## Risks
Security-sensitive callers must not over-interpret these digests; compatibility and collision characteristics matter at integration boundaries.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Digest` signature for the `4.05` directory.
- Surface metrics for regression spotting: 1 type declarations, 11 values, 1 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: externals present, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
