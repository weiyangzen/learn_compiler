# Research: sources/gcc/gcc/diagnostics/text-sink.cc

## Purpose
`text-sink.cc` implements GCC's classic human-readable diagnostics sink for stderr. It turns `diagnostic_info` objects, rich locations, optional diagrams, and metadata into formatted text output, while also supporting buffering and printer reconfiguration.

## Important APIs/Data Structures
- `diagnostics::text_sink_buffer` is the concrete `per_sink_buffer` used when diagnostics buffering redirects pretty-printer output into a sink-local `output_buffer`.
- `diagnostics::text_sink` implements sink hooks such as `on_report_diagnostic`, `on_report_verbatim`, `on_diagram`, `after_diagnostic`, `set_buffer`, and `make_per_sink_buffer`.
- Prefix and location helpers are central: `build_prefix`, `build_indent_prefix`, `file_name_as_prefix`, `get_location_text`, `maybe_line_and_column`, and `report_current_module`.
- Metadata rendering is split into `print_any_cwe`, `print_any_rules`, and `print_option_information`.
- Include/module suppression state is tracked with `m_last_module` and `m_includes_seen`.

## Control Flow
- `on_report_diagnostic` is the main entry point. It calls the context's text starter, emits formatted message text, appends CWE/rule/option metadata, optionally prints nested locations, and finishes through the context's text finalizer.
- `default_text_starter` emits include/module context through `report_current_module` and then installs the prefix built from severity, color, and location.
- `default_text_finalizer` forces a newline, prints the locus via `diagnostic_show_locus`, restores the prefix, and flushes.
- `after_diagnostic` prints any path explanation attached to the rich location after the main message.
- Buffer switching goes through `set_buffer`: the sink saves the original pretty-printer buffer once, swaps in a `text_sink_buffer` buffer for deferred output, and restores the saved buffer when buffering ends.
- `update_printer` clones either the reference printer or the sink's own printer settings, preserving color and URL formatting and syncing source-printing options from the context.

## Dependencies
- Relies on diagnostics infrastructure: `diagnostics/sink.h`, `diagnostics/buffering.h`, `diagnostics/diagram.h`, `diagnostics/paths.h`, `diagnostics/metadata.h`, and `diagnostics/client-data-hooks.h`.
- Uses pretty-printer and output-buffer services from GCC core runtime, including prefix management, URL support, color support, and formatted flushing.
- Uses source map and line-map facilities to reconstruct include stacks and module import context.
- Uses `diagnostics/url.h` indirectly through printer URL formatting and `pp_begin_url`/`pp_end_url`.

## Integration Points
- Installed as the standard text sink for a `diagnostics::context`.
- Honors context callbacks `text_starter` and `text_finalizer`, making it the default implementation that language front ends can specialize around.
- Consumes metadata supplied by diagnostics producers, including CWE ids, coding-rule data, option ids, and rich-location paths.
- Coordinates with diagram themes to decide whether nested bullets can use Unicode.

## Risks
- Prefix, newline, and buffer state are mutable printer-side state; prefix restoration bugs would corrupt later diagnostics.
- `m_includes_seen` intentionally suppresses repeated include stacks. If source-map assumptions change, include/module reporting can become misleading.
- Nested-diagnostic formatting has several interacting toggles (`m_show_nesting`, `m_show_locations_in_nesting`, `m_show_nesting_levels`); regressions are likely to be presentation regressions rather than hard failures.
- URL/color behavior depends on cloning the right printer state. Mis-handling `m_follows_reference_printer` would desynchronize output capabilities from the context.

## Test/Build Signals
- No dedicated selftests appear in this file.
- Build-time signal is strong because this is on the main diagnostics path and depends on many core headers; interface drift will usually fail to compile quickly.
- Runtime checking is present through `gcc_assert` and `gcc_checking_assert`, especially around buffering and location formatting assumptions.
