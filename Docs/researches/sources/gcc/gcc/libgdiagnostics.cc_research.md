# Research: sources/gcc/gcc/libgdiagnostics.cc

## Purpose
`libgdiagnostics.cc` is the implementation of GCC's `libgdiagnostics` C API. It builds a standalone diagnostics manager on top of GCC's internal diagnostics infrastructure, exposing location management, sink management, diagnostic construction, fix-it collection, execution paths, directed graphs, message buffers, and limited private replay hooks.

## Important APIs and Data Structures
- Internal utility/storage types:
  - `owned_nullable_string` for owned nullable C strings.
  - `content_buffer` for cached file content.
  - `diagnostic_file`, `diagnostic_physical_location`, `diagnostic_logical_location`.
- Sink layer:
  - abstract `sink`
  - `diagnostic_text_sink`
  - `sarif_sink`
- Manager/core state:
  - `struct diagnostic_manager` containing `diagnostics::context m_dc`, `line_maps m_line_table`, `physical_location_maker`, version info, sink list, file/location caches, logical-location uniquing map, change set, and debug flags.
  - `impl_diagnostic_client_data_hooks` and `impl_client_version_info` adapt GCC diagnostics callbacks to libgdiagnostics-managed metadata.
- Diagnostic assembly:
  - `struct diagnostic` wraps `rich_location`, metadata, rules, graphs, labels, execution path, and nesting level.
  - `impl_rich_location`, `impl_range_label`, `impl_rule`.
- Graph and path support:
  - `diagnostic_graph`, `diagnostic_node`, `diagnostic_edge`
  - `diagnostic_execution_path`
  - `libgdiagnostics_path_event`, `libgdiagnostics_path_thread`
  - `prebuilt_digraphs` and local lazy digraph wrappers built on `lazily_created`.
- Message buffering:
  - `diagnostic_message_buffer`
  - `pp_element_message_buffer`
- API-boundary safety:
  - `FAIL_IF_NULL` macro aborts on contract violations.

## Control Flow
The central lifecycle starts with `diagnostic_manager_new`, which allocates a `diagnostic_manager`. Its constructor initializes line maps, a diagnostics context with no default sinks, environment-driven color/URL settings, default source-printing options, client-data hooks, and a fix-it `change_set`.

Diagnostics are built incrementally. `diagnostic_begin` allocates a `diagnostic`; callers then attach metadata, locations, labels, logical location, fix-it hints, execution paths, or graphs. `diagnostic_finish` and `diagnostic_finish_via_msg_buf` set `progname`, forward to `diagnostic_manager::emit_va` or `emit_msg_buf`, and delete the finished diagnostic. `emit_va` is the main reporting path: it sets the global `line_table`, records the current diagnostic for hook callbacks, creates a `diagnostic_info`, injects metadata and nesting level, reports through GCC's diagnostics context, collects auto-applicable fix-its into the change set, remembers the logical location for later text prefixes, and clears transient state.

Location creation is manager-owned and cached. Files are uniqued by filename, physical locations by `location_t`, and logical locations by a value-keyed `std::map`. This lets later APIs compare by pointer identity and recover associated file data. Execution-path events and graph attachments preserve richer structured context for text and SARIF sinks, while message buffers store tokenized formatted output that can later be replayed through pretty-printer markup machinery.

## Dependencies
- GCC diagnostics stack: `diagnostic.h`, `diagnostics/*` components for color, file-cache, URLs, metadata, paths, SARIF, text sinks, digraphs, state graphs, logical locations, dumping, changes, and physical-location creation.
- Pretty-print/token infrastructure: `pretty-print-format-impl.h`, `pretty-print-markup.h`, `pretty-print-token-buffer.h`.
- GCC line-map and core runtime services from `system.h`, `coretypes.h`, `intl.h`, and allocation/string helpers.
- Private header `libgdiagnostics-private.h` and public headers `libgdiagnostics.h`.
- `lazily-created.h` is used indirectly via lazy digraph wrappers and must be available through the include chain or surrounding build context.

## Integration Points
- Implements every public function declared in `libgdiagnostics.h`, plus the private hooks from `libgdiagnostics-private.h`.
- Bridges to GCC's internal `diagnostics::context`, so behavior such as formatting, SARIF serialization, text sink prefixing, fix-it diff generation, and path rendering all inherit GCC core diagnostics behavior.
- Uses client-data hooks to provide tool metadata, logical-location naming, and SARIF source-language lookup from lib-managed objects.
- `diagnostic_text_sink::text_starter` customizes text output by printing an "In function/member/..." banner when the current logical location changes.
- `diagnostic_manager_add_sink_from_spec` integrates with GCC's output-spec parser to honor the same sink specification syntax used by `-fdiagnostics-add-output`.

## Risks
- The library mutates the global `line_table` pointer for compatibility with GCC subsystems that still expect it, which is a coupling and thread-safety hazard called out by an in-code TODO.
- `FAIL_IF_NULL` aborts the process on API misuse rather than reporting recoverable errors, so libgdiagnostics is intentionally strict but not robust against hostile callers.
- Ownership transfer is complex around graphs, execution paths, and message buffers; correctness relies on disciplined raw-pointer handoff and immediate wrapping in `unique_ptr`.
- The manager caches files, locations, and logical locations for the manager lifetime, so long-lived managers can accumulate memory.
- Text and SARIF behavior depend heavily on GCC internals; upstream changes to diagnostics, pretty-print tokens, or logical-location machinery can alter libgdiagnostics semantics.

## Test/Build Signals
- The file has many assertion and abort paths: null contract failures, invalid enum values, and impossible token kinds produce immediate hard failures.
- Debugging helpers exist for files, locations, logical locations, and message buffers; they provide strong runtime observability for API tests.
- Successful integration is signaled by correct text sink output, valid SARIF sink output at release time, and coherent patch diffs from accumulated fix-its.
- Feature coverage should include grouping, logical-location banners, buffered file content, fix-it patch generation, message-buffer replay, graph attachment, execution paths, sink-from-spec parsing, and private replay-only entrypoints.
