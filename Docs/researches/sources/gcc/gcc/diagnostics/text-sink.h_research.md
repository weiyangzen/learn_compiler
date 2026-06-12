# Research: sources/gcc/gcc/diagnostics/text-sink.h

## Purpose
`text-sink.h` declares the `diagnostics::text_sink` class, GCC's classic text-output sink for diagnostics. The header defines the public sink surface, configuration knobs for nested-output presentation, and the state needed to track source-printing and include/module context.

## Important APIs/Data Structures
- `class diagnostics::text_sink : public sink` is the main type exported by the header.
- Public sink overrides include `make_per_sink_buffer`, `set_buffer`, `on_report_diagnostic`, `on_report_verbatim`, `on_diagram`, `after_diagnostic`, `update_printer`, and `follows_reference_printer_p`.
- Formatting helpers exposed on the class include `build_prefix`, `file_name_as_prefix`, `build_indent_prefix`, `print_path`, `get_location_text`, `get_location_print_policy`, `report_current_module`, and `append_note`.
- Presentation state includes `m_source_printing`, `m_follows_reference_printer`, `m_show_nesting`, `m_show_locations_in_nesting`, and `m_show_nesting_levels`.
- Context-tracking state includes `m_saved_output_buffer`, `m_column_policy`, `m_last_module`, and `m_includes_seen`.

## Control Flow
- The constructor binds the sink to a `diagnostics::context`, optionally adopts explicit `source_printing_options`, and records whether it should mirror the context's reference printer.
- Reporting control flow is virtualized through the sink interface: callers use the base `sink` API, and `text_sink` provides the text-oriented implementations.
- Buffering is explicitly part of the interface: users can create a per-sink buffer and install or remove it via `set_buffer`.
- The nesting setters (`set_show_nesting`, `set_show_locations_in_nesting`, `set_show_nesting_levels`) alter later formatting decisions rather than causing immediate output.

## Dependencies
- Inherits from `diagnostics/sink.h` and therefore depends on the broader diagnostics context/printer model.
- Exposes `column_policy`, `location_print_policy`, `expanded_location`, `label_text`, `paths::path`, `logical_locations::key`, and `digraphs::digraph` types from other GCC diagnostics and source-location subsystems.
- Uses GCC hash containers for include tracking.

## Integration Points
- Intended to be instantiated by diagnostics context setup as the standard stderr-oriented sink.
- Provides no-op implementations for `report_global_digraph` and `report_digraph_for_logical_location`, documenting that digraph reports are ignored for text output while still satisfying the common sink interface.
- Can either follow the diagnostics context's reference printer or own its own color/URL configuration, which matters when alternate sinks are added after context initialization.

## Risks
- The header exposes many helper methods that are logically tied to printer internals; external callers can create tight coupling to output formatting details.
- `m_source_printing` is a reference member, so constructor choices determine aliasing lifetime and update behavior.
- The sink interface includes both general diagnostics hooks and text-specific helper methods, so API changes in the base sink or pretty-printer layers propagate here quickly.

## Test/Build Signals
- This header has no local tests.
- It is a compile-time contract for `text-sink.cc` and any code constructing or querying text sinks; signature mismatches should surface immediately during compilation.
- The explicit virtual overrides are a build signal that interface changes in `diagnostics::sink` will force this class to be updated.
