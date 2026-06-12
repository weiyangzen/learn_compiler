# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/arg.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Arg`. Defines command-line option specifications, parsing behavior, and help/usage reporting for console entry points. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 5 type declarations, 14 values, 0 externals, 2 exceptions, and 0 module/module-type declarations.
- Key declared types: `spec`, `key`, `doc`, `usage_msg`, and `anon_fun`.
- Key callable entry points: `parse`, `parse_dynamic`, `parse_argv`, `parse_argv_dynamic`, `parse_and_expand_argv_dynamic`, `parse_expand`, `usage`, `usage_string`, `align`, and `current`.
- Exceptions surfaced directly by the interface: `Help` and `Bad`.

## Control Flow
Control flow centers on building a spec list, feeding argv through the parser, and dispatching user callbacks or anonymous-argument handlers as options are consumed.

## Dependencies
- signature-visible dependencies stay mostly within core builtin/stdlib types. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates most directly with process startup code and user-defined callbacks that implement each option's effect.

## Risks
The main risks are callback ordering, premature process termination through usage/error helpers, and subtle CLI behavior changes if option specs diverge across versions.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Arg` signature for the `4.05` directory.
- Surface metrics for regression spotting: 5 type declarations, 14 values, 0 externals, 2 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
