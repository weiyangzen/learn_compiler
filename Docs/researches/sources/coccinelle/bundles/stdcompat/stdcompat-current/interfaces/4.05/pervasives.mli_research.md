# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/pervasives.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Pervasives`. Defines the broad baseline standard-library surface: I/O, conversions, references, exceptions, and common operators/types. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 9 type declarations, 86 values, 54 externals, 1 exceptions, and 1 module/module-type declarations.
- Key declared types: `fpclass`, `in_channel`, `out_channel`, `open_flag`, `'a ref`, `('a, 'b) result`, `('a, 'b, 'c, 'd, 'e, 'f) format6`, and `('a, 'b, 'c, 'd) format4`.
- Key callable entry points: `invalid_arg`, `failwith`, `min`, `max`, `abs`, `max_int`, `min_int`, `lnot`, `infinity`, and `neg_infinity`.
- Exceptions surfaced directly by the interface: `Exit`.
- Higher-level abstraction hooks: `LargeFile`.

## Control Flow
Control flow spans the entire language runtime surface, from primitive operators and reference mutation to channel I/O, formatting, and exception-driven control transfer.

## Dependencies
- signature-visible module references: `CamlinternalFormatBasics`. runtime primitives: `%raise`, `%raise_notrace`, `%compare`, `%boolnot`, `%loc_LOC`, `%loc_FILE`, `%loc_LINE`, and `%loc_MODULE`. deprecation markers present: 2. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with nearly every OCaml compilation unit because it defines the ambient pre-opened standard environment.

## Risks
Because this module is ambient and broad, even small signature drift can create wide compatibility fallout across downstream code.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Pervasives` signature for the `4.05` directory.
- Surface metrics for regression spotting: 9 type declarations, 86 values, 54 externals, 1 exceptions, and 1 module/module-type declarations.
- Explicit compatibility cues in the file: externals present, deprecations present, and functor/module abstractions present.
