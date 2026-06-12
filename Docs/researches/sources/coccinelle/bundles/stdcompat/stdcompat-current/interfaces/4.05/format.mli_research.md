# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/format.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Format`. Defines the pretty-printing engine, formatter state, tag hooks, and typed formatting entry points. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 4 type declarations, 121 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: `tag`, `formatter_out_functions`, `formatter_tag_functions`, and `formatter`.
- Key callable entry points: `open_box`, `close_box`, `print_string`, `print_as`, `print_int`, `print_float`, `print_char`, `print_bool`, `print_space`, and `print_cut`.

## Control Flow
Callers configure formatter callbacks/state, open boxes and tags, stream pretty-print commands, and flush the formatter once layout decisions have been resolved.

## Dependencies
- signature-visible module references: `Buffer` and `Format`. deprecation markers present: 16. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with `Printf`-style producers, pretty-printers, compiler diagnostics, REPL output, and buffer/channel sinks.

## Risks
Mismanaged boxes, flush timing, or custom output/tag callbacks can produce malformed output or hidden buffering issues.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Format` signature for the `4.05` directory.
- Surface metrics for regression spotting: 4 type declarations, 121 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, deprecations present, and no nested functor/module abstractions exposed.
