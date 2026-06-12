# Research: sources/gcc/gcc/diagnostics/kinds.def

## Purpose
`kinds.def` is the single source of truth for GCC diagnostic severities/kinds. It uses the `DEFINE_DIAGNOSTIC_KIND` macro pattern so multiple translation units can derive enums, text tables, debug strings, and color mappings from one ordered list.

## Important APIs/Data Structures
- Each `DEFINE_DIAGNOSTIC_KIND(name, text_prefix, color_name)` entry defines one logical diagnostic kind.
- Special semantic entries include `unspecified` and `ignored`, which represent state in classification machinery rather than user-facing emissions.
- User-visible kinds include `fatal`, `ice`, `error`, `sorry`, `warning`, `anachronism`, `note`, `debug`, and `path`.
- Transitional/internal kinds include `pedwarn`, `permerror`, `werror`, and `ice_nobt`.

## Control Flow
There is no runtime control flow in this file; instead, inclusion sites define `DEFINE_DIAGNOSTIC_KIND` differently and include `kinds.def` to generate code or data. Ordering matters: `unspecified` must remain first so it maps to zero, and comments document the semantics depended on by option-classification logic.

## Dependencies
The file depends on inclusion from clients that define `DEFINE_DIAGNOSTIC_KIND`. It is consumed by `kinds.h` and by implementation files that need text/debug/color tables.

## Integration Points
Diagnostic classification, option override logic, sink styling, and path/locus printing all depend on the stable set and ordering of kinds declared here. `kind::path` is especially important for path-output labeling, while `ignored` and `unspecified` are integration points for pragma and command-line classification state.

## Risks
- Reordering or removing entries can silently break enum stability assumptions in diagnostics code.
- The text prefixes and color names are shared contracts; mismatches with sink rendering tables create inconsistent output.
- The comments encode semantic invariants that are not enforced mechanically.

## Test/Build Signals
This file is indirectly validated by any code that includes it to build enums or lookup tables. Build failures occur quickly if the macro contract changes, while behavioral regressions appear in classification tests and sink output tests that rely on specific kinds.
