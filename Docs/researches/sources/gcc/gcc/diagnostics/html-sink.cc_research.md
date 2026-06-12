# Research: sources/gcc/gcc/diagnostics/html-sink.cc

## Purpose
`html-sink.cc` implements the experimental HTML diagnostics sink. It translates diagnostic groups, messages, source loci, paths, metadata, fix-it patches, and optional graphs into an XHTML document with PatternFly-oriented styling and optional JavaScript navigation.

## Important APIs/Data Structures
- `html_generation_options` carries feature toggles for CSS, JavaScript, state diagrams, SARIF graph dumps, and dot-source dumps.
- `html_sink_buffer` is the per-sink buffering implementation used when diagnostics are buffered before flush.
- `html_builder` owns the XML document skeleton and performs almost all rendering work.
- `html_path_label_writer` annotates per-event spans in HTML path output and registers focus IDs for keyboard navigation.
- `html_token_printer` converts pretty-printer token streams into nested HTML spans/anchors without depending on raw text formatting.
- `html_sink` and `html_file_sink` adapt `html_builder` to the generic `diagnostics::sink` interface and file-backed output.

## Control Flow
Construction builds a document with `<html>`, `<head>`, `<title>`, and `<body>` plus a diagnostics container. Depending on generation options it injects external PatternFly stylesheets, inline CSS, and keyboard-navigation JavaScript. During emission, `html_sink::on_report_diagnostic` forwards to `html_builder::on_report_diagnostic`, which decides whether the diagnostic is top-level, nested, or buffered and then calls `make_element_for_diagnostic`.

`make_element_for_diagnostic` assigns a unique diagnostic ID, renders severity styling/iconography, replays the pretty-printer output through `html_token_printer`, appends metadata and controlling-option markup, emits logical and physical location fields when they change, delegates source/fix-it locus rendering to `context::maybe_show_locus_as_html`, and optionally embeds execution-path HTML via `print_path_as_html`. It also adds digraph visualizations from `metadata`, and renders a generated patch from `changes::change_set` when fix-its exist. `end_group` flushes the current top-level diagnostic into the document, and `flush_to_file` finalizes JavaScript `focus_ids` before dumping the XML document to disk.

## Dependencies
- Core sink and buffering abstractions from `diagnostics/sink.h` and `diagnostics/buffering.h`.
- Metadata, paths, changes, client-data hooks, logging, and output-file support from the diagnostics subsystem.
- XML/HTML primitives from `xml.h` and `xml-printer.h`.
- Graph/state support from `diagnostics/digraphs.h`, `diagnostics/state-graphs.h`, `graphviz.h`, and `json.h`.
- Pretty-printer tokenization and URLification helpers.
- Selftest infrastructure and XML assertion helpers.

## Integration Points
This file is the HTML backend selected through `make_html_sink` and `open_html_output_file`, and it is also instantiated indirectly by the output-spec DSL. It consumes generic `diagnostic_info`, `rich_location`, metadata, logical-location hooks, path objects, fix-it edits, and global/per-logical-location graphs. It also relies on the generic context for option labels/URLs, source printing, and logging.

## Risks
- HTML generation is stateful across grouped/nested diagnostics; incorrect begin/end-group sequencing will trip assertions or mis-nest output.
- The sink depends on many optional subsystems, so regressions in token printers, path HTML printing, graph generation, or logical-location hooks surface here quickly.
- Inline JavaScript assumes a non-empty `focus_ids` array and DOM IDs that remain unique across the document.
- `html_token_printer` deliberately tolerates unbalanced pretty-printer markup; that contains bad token streams but can still mask upstream formatting bugs.
- `open_html_output_file` and destructor-based flushing make output timing implicit; failures late in emission can leave partially written files.

## Test/Build Signals
`CHECKING_P` selftests cover token-to-HTML conversion, a basic emitted diagnostic document, and metadata rendering. Build success also depends on XML, graphviz, JSON, and pretty-printer components matching the builder’s expectations, since this file sits at a broad integration boundary.
