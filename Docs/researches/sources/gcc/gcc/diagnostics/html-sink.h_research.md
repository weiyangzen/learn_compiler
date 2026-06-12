# Research: sources/gcc/gcc/diagnostics/html-sink.h

## Purpose
`html-sink.h` declares the public HTML-output entry points for the diagnostics subsystem. It exposes the HTML sink factory, default output-file opener, path-to-HTML helper, and the option bundle controlling HTML generation features.

## Important APIs/Data Structures
- `diagnostics::html_generation_options` stores booleans for CSS, JavaScript, state-diagram display, SARIF graph dumps, and dot-source dumps.
- `open_html_output_file` opens a default `<base>.html` output file and packages it as `diagnostics::output_file`.
- `make_html_sink` constructs a `diagnostics::sink` implementation for HTML emission.
- `print_path_as_html` exposes path rendering for reuse by the HTML sink and any other HTML-producing diagnostic tooling.

## Control Flow
Users configure an `html_generation_options` instance, obtain or supply an `output_file`, and call `make_html_sink`. The resulting sink later invokes `print_path_as_html` internally when a diagnostic carries a path. If no explicit file name is provided, callers typically reach `open_html_output_file` to derive a default output path from the main input base name.

## Dependencies
The header depends on the generic sink abstraction and the `output_file` RAII wrapper. It also assumes forward visibility of `xml::printer`, `paths::path`, `html_label_writer`, `source_print_policy`, `context`, and line-map types through the surrounding GCC diagnostics headers.

## Integration Points
This header is used by output selection code such as `output-spec.cc`, by the HTML sink implementation itself, and by path-rendering code that wants to produce HTML fragments independent of full-document emission.

## Risks
- The declarations expose several cross-subsystem types without owning them, so include-order correctness matters.
- Because `print_path_as_html` is reusable outside the sink, callers must provide a compatible diagnostics context and source-print policy or they may get inconsistent rendering.

## Test/Build Signals
The header has no direct tests, but it is exercised by `html-sink.cc` selftests and by output-spec parsing paths that instantiate the HTML sink. Build health is signaled by successful linkage between this interface and XML/path/output-file implementations.
