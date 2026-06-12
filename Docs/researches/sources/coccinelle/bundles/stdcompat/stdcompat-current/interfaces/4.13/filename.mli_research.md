# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/filename.mli

## Purpose
Provides path manipulation, suffix/extension utilities, temporary-file helpers, and filesystem naming conventions.

The signature declares 0 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 22 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `current_dir_name` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `parent_dir_name` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `dir_sep` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `concat` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `is_relative` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `is_implicit` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `check_suffix` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `chop_suffix` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.

## Control Flow
Most functions are pure path rewrites, while temporary-file helpers and normalization utilities interact with the OS or filesystem conventions.

## Dependencies
- Channel IO types (`in_channel`/`out_channel`)
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.

## Risks
- Path helpers inherit platform-specific separators, temporary-directory behavior, and race conditions around filesystem state.
- Temporary file creation must still be paired with cleanup and permission discipline.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/filename.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- The file is a pure signature surface with no inline implementation clues, so confidence must come from downstream type-checking and behavioral tests of modules that implement or wrap it.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
