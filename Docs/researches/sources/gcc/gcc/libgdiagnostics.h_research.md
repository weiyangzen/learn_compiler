# Research: sources/gcc/gcc/libgdiagnostics.h

## Purpose
`libgdiagnostics.h` defines the public C API for emitting diagnostics using GCC's diagnostics engine as a library. It presents opaque handles and stable entrypoints for clients that need text diagnostics, SARIF output, source locations, logical locations, fix-it hints, execution paths, graphs, and message-buffer-based rich text assembly.

## Important APIs and Data Structures
- Compatibility and attribute macros:
  - `LIBGDIAGNOSTICS_GCC_VERSION`
  - `LIBGDIAGNOSTICS_PARAM_MUST_BE_NON_NULL`
  - `LIBGDIAGNOSTICS_PARAM_CAN_BE_NULL`
  - format-string annotation helpers.
- Opaque core handles:
  - `diagnostic_manager`, `diagnostic`, `diagnostic_text_sink`
  - `diagnostic_file`, `diagnostic_physical_location`, `diagnostic_logical_location`
  - `diagnostic_execution_path`, `diagnostic_message_buffer`
  - `diagnostic_graph`, `diagnostic_node`, `diagnostic_edge`
- Enumerations:
  - `diagnostic_colorize`
  - `diagnostic_sarif_version`
  - `diagnostic_logical_location_kind_t`
  - `diagnostic_level`
- Major API families:
  - manager lifetime and metadata
  - sink creation and text-sink configuration
  - file/location/logical-location creation and debug dumping
  - diagnostic grouping and stepwise construction
  - fix-it hints
  - execution path creation and event addition
  - graph creation and manipulation
  - message-buffer creation and token appending
- ABI feature macros mark optional additions such as logical-location accessors, sink-from-spec support, analysis-target setting, message buffers, and debug physical-location toggles.

## Control Flow
The public usage pattern is intentionally staged. A client creates a `diagnostic_manager`, configures metadata and output sinks, creates files and locations, optionally begins a group, starts a `diagnostic`, adds metadata and structure, then finishes the diagnostic. Finished diagnostics are emitted to sinks, and `diagnostic_manager_release` flushes deferred outputs such as SARIF and cleans up manager-owned state.

The API also supports richer object graphs. Execution paths can be attached directly to diagnostics or created independently and later transferred. Directed graphs can be reported globally or attached to individual diagnostics. Message buffers allow callers to build structured, tokenized text with URLs, quotes, colors, and event IDs, then consume that text in diagnostics, graph descriptions, labels, or path events.

## Dependencies
- Standard C headers `stdarg.h` and `stdio.h`.
- GCC-style attribute support when compiled with GCC.
- The header is language-neutral for C and C++ callers via `extern "C"` guards, but some opaque types represent objects implemented in C++.

## Integration Points
- This header is the stable boundary implemented by `libgdiagnostics.cc`.
- The C++ convenience wrapper in `libgdiagnostics++.h` mirrors this API closely.
- ABI feature macros allow clients to compile conditionally against newer library capabilities without assuming every deployment has the latest interface.
- The sink-spec and analysis-target APIs align the library with GCC's own diagnostics command-line model and SARIF artifact semantics.

## Risks
- The API is broad and pointer-heavy, with ownership transfer encoded by function naming and comments rather than stronger types.
- Several strings are described as borrowed or owned depending on function, so clients must read the contract carefully to avoid lifetime bugs.
- Some capabilities are version-gated by ABI macros; clients that ignore those guards risk compile or link failures against older library builds.
- The public header documents deferred concerns such as thread safety, warning enablement, and binary-file locations, indicating limits in the current design.

## Test/Build Signals
- Compile-time signals include attribute checking for nullability and format strings, plus presence or absence of ABI feature macros.
- Runtime correctness should be validated across both immediate-output text sinks and release-time SARIF sinks.
- Good regression targets include source range formatting, logical-location accessors, grouped diagnostics, fix-it patch generation, graph/event APIs, message-buffer formatting, and debug physical-location reporting.
