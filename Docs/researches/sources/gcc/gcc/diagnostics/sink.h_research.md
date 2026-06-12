# Research: sources/gcc/gcc/diagnostics/sink.h

## Purpose
`sink.h` defines the abstract backend interface for diagnostic output formats. Each `-fdiagnostics-output-format=` mode is expected to implement this contract so the diagnostics context can route formatted diagnostics, diagrams, graphs, and buffering events uniformly.

## Important APIs/Data Structures
- `diagnostics::sink`: primary abstract base class for output formats.
- `sink::extension`: plugin-style nested abstraction that can augment a sink and participate in dumping/finalization.
- Lifecycle/output hooks: `dump_kind`, `dump`, `set_main_input_filename`, `make_per_sink_buffer`, `set_buffer`, `on_begin_group`, `on_end_group`, `on_report_diagnostic`, `on_report_verbatim`, `on_diagram`, `after_diagnostic`, `update_printer`, `report_global_digraph`, and `report_digraph_for_logical_location`.
- Capability queries: `machine_readable_stderr_p` and `follows_reference_printer_p`.
- Shared state: `m_context`, cloned `m_printer`, and a private vector of sink extensions.
- `output_format_init(...)`: external setup entry point for choosing and installing an output format.

## Control Flow
- A concrete sink is constructed with a `context`, which clones the reference printer.
- Context-level group boundaries map to `on_begin_group` and `on_end_group`.
- Diagnostic emission culminates in `on_report_diagnostic`, while diagrams and digraphs have dedicated hooks.
- Buffer-aware sinks create a format-specific `per_sink_buffer`, receive it back through `set_buffer`, and can flush or regroup results as needed.
- Extensions can be attached dynamically and later finalized through `finalize_extensions()`.

## Dependencies
- Includes `diagnostic.h` and `diagnostics/logical-locations.h`.
- Forward-references `text_sink`, `per_sink_buffer`, `diagram`, `digraphs::digraph`, and other diagnostics runtime types through the surrounding headers.

## Integration Points
- `sarif-sink.h/.cc` is a concrete implementation of this abstraction in the listed subset.
- Diagnostic contexts, buffer managers, printers, and plugins all meet at this interface.
- Logical-location-specific digraph reporting is explicitly part of the contract, showing that sinks may need to serialize more than plain text.

## Risks
- The interface is broad; partial implementations can miss important hooks such as grouping or printer updates.
- `follows_reference_printer_p()` and `update_printer()` require careful coordination when color or URL settings change.
- Extensions hold a back-reference to the sink, so lifetime ordering matters.

## Test/Build Signals
- The `dump()` methods and extension `finalize()` hook imply checked-build introspection and teardown validation are expected.
- The abstract shape pushes most real validation into concrete sink selftests and integration tests.
