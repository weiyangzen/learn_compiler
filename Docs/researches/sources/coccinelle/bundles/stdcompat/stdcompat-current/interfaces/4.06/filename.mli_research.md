# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.06/filename.mli

## Purpose
This file is the OCaml 4.06 stdcompat signature snapshot for `Filename`. Defines path parsing, concatenation, temporary-file naming, and platform-sensitive filename utilities. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 0 type declarations, 19 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: none beyond builtins are introduced directly in this signature.
- Key callable entry points: `current_dir_name`, `parent_dir_name`, `dir_sep`, `concat`, `is_relative`, `is_implicit`, `check_suffix`, `chop_suffix`, `extension`, and `remove_extension`.

## Control Flow
The API composes path strings, inspects suffixes/basenames, and delegates temp-file or path-normalization details to platform-aware helpers.

## Dependencies
- signature-visible module references: `Filename`. deprecation markers present: 1. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with file I/O, build tooling, temp artifact creation, and platform-portable path handling.

## Risks
Platform-specific path rules, temp-file races, and assumptions about separators/suffix behavior are the primary risks.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Filename` signature for the `4.06` directory.
- Surface metrics for regression spotting: 0 type declarations, 19 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, deprecations present, and no nested functor/module abstractions exposed.
