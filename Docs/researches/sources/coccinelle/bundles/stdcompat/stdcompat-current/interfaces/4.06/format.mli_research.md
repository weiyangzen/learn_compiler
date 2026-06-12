# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.06/format.mli

## Purpose
This file is the OCaml 4.06 stdcompat signature snapshot for `Format`. Defines the pretty-printing engine, formatter state, tag hooks, and typed formatting entry points. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 6 type declarations, 127 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: `formatter`, `tag`, `formatter_out_functions`, `formatter_tag_functions`, `symbolic_output_item`, and `symbolic_output_buffer`.
- Key callable entry points: `pp_open_box`, `open_box`, `pp_close_box`, `close_box`, `pp_open_hbox`, `open_hbox`, `pp_open_vbox`, `open_vbox`, `pp_open_hvbox`, and `open_hvbox`.

## Control Flow
Callers configure formatter callbacks/state, open boxes and tags, stream pretty-print commands, and flush the formatter once layout decisions have been resolved.

## Dependencies
- signature-visible module references: `Buffer` and `Format`. deprecation markers present: 6. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with `Printf`-style producers, pretty-printers, compiler diagnostics, REPL output, and buffer/channel sinks.

## Risks
Mismanaged boxes, flush timing, or custom output/tag callbacks can produce malformed output or hidden buffering issues.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Format` signature for the `4.06` directory.
- Surface metrics for regression spotting: 6 type declarations, 127 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, deprecations present, and no nested functor/module abstractions exposed.
