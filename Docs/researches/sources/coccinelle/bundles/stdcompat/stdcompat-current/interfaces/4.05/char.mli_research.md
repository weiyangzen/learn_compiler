# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/char.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Char`. Defines character classification, escaping, and ASCII-oriented conversion helpers. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 1 type declarations, 8 values, 2 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: `t`.
- Key callable entry points: `chr`, `escaped`, `lowercase`, `uppercase`, `lowercase_ascii`, `uppercase_ascii`, `compare`, `equal`, `code`, and `unsafe_chr`.

## Control Flow
Most flows are branchless utility calls: classify a character, convert case or code-point representation, and emit escaped/string forms when needed.

## Dependencies
- signature-visible module references: `Char`. runtime primitives: `%identity`. deprecation markers present: 2. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates into lexers, parsers, escaping/printing code, and ASCII-oriented protocol handling.

## Risks
The interface is ASCII-centric in many places, so applying it to full-Unicode text without a higher-level layer is a common correctness risk.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Char` signature for the `4.05` directory.
- Surface metrics for regression spotting: 1 type declarations, 8 values, 2 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: externals present, deprecations present, and no nested functor/module abstractions exposed.
