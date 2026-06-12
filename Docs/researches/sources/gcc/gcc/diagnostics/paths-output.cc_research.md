# Research: sources/gcc/gcc/diagnostics/paths-output.cc

## Purpose
`paths-output.cc` implements rendering of diagnostic execution paths for both text and HTML outputs. It groups low-level path events into printable ranges, preserves interprocedural structure, draws control-flow links between events, and provides extensive selftests for corner cases.

## Important APIs/Data Structures
- `path_print_policy` packages source-printing and diagram-theme policy.
- `path_label` is a `range_label` subclass that turns a sequence of path events into locus labels, optionally colorized and emoji-annotated.
- `event_range` groups consecutive events that can be shown together in one locus rendering; it also tracks per-source-line edge constraints through `per_source_line_info`.
- `per_thread_summary` groups ranges by thread and tracks stack-depth limits and swimlane identity.
- `path_summary` is the global grouped representation used for both text and HTML printing.
- `thread_event_printer` prints one thread’s ranges while maintaining indentation/vertical-edge state.
- Public entry points are `diagnostics::text_sink::print_path` and `diagnostics::print_path_as_html`.

## Control Flow
`text_sink::print_path` selects behavior based on `path_format`. For `DPF_SEPARATE_EVENTS`, it emits one note per event. For `DPF_INLINE_EVENTS`, it constructs a `path_summary`, clears the pretty-printer prefix, and delegates to `print_path_summary_as_text`. `print_path_as_html` follows the same summarization path but calls `print_path_summary_as_html` instead.

`path_summary` scans the path’s events in order, creating or extending `event_range` objects whenever events remain mergeable under thread, function, stack-depth, location, and edge-layout constraints. `event_range::maybe_add_event` enforces those invariants and checks whether source-label linking can still be rendered by the locus-printing code. Text printing then walks ranges in global order, using `thread_event_printer` to emit headers, interprocedural push/pop ASCII art, and calls into `event_range::print_as_text` for actual source+locus output. HTML printing performs analogous work but groups ranges into nested stack-frame tables, emits SVG arrows for depth transitions, and delegates event labeling to an optional `html_label_writer`.

The file also handles fallback behavior when source text is unavailable, macro-expansion unwinding for macro-based event locations, thread headers for multithreaded paths, and path-event column-data checks used by selftests. The bottom half of the file is a dense suite of selftests covering empty paths, intra/interprocedural traces, recursion, and many edge-layout/control-flow scenarios.

## Dependencies
- Core path abstractions from `diagnostics/paths.h`.
- `text_sink`, `html-sink`, source-printing policy/effects, and file-cache support.
- Macro-unwinding for macro-based event notes.
- Pretty-printer markup, text-art themes, XML printers, and GCC rich-location machinery.
- Extensive selftest helpers for synthetic paths and line-table cases.

## Integration Points
This file is the shared backend for path rendering across text and HTML sinks. It consumes `paths::path`, event/thread/logical-location data, source-printing options, and line maps, and it produces the execution-path sections embedded by sinks such as the HTML builder.

## Risks
- The consolidation heuristics are complex and tightly coupled to what the source-locus renderer can legally draw; small changes can break edge layout or lose grouping opportunities.
- Path printing is sensitive to line/column accuracy, macro-origin locations, and stack-depth semantics.
- Interprocedural and multithreaded output share infrastructure, so regressions in swimlane or frame tracking can corrupt both text and HTML renderings.
- The file contains a large amount of rendering logic with many hidden invariants around edge columns and frame transitions.

## Test/Build Signals
This file has the strongest test signal in the subset: `paths_output_cc_tests` runs numerous selftests for empty, intra/interprocedural, recursive, and control-flow-heavy paths across line-table cases. Successful builds and passing selftests provide high confidence because both text and HTML path renderers depend on this implementation.
