# Research: sources/gcc/gcc/diagnostics/sarif-sink.cc

## Purpose
`sarif-sink.cc` is the main machine-readable diagnostics backend for SARIF output. It translates GCC diagnostics, paths, fix-it hints, logical locations, diagrams, graphs, artifacts, and ICE notifications into a SARIF object graph, then serializes it as JSON or streams individual results over a socket.

## Important APIs/Data Structures
- `sarif_builder`: central orchestrator that accumulates invocation state, result objects, artifact tables, rule metadata, CWE metadata, logical-location cache, run-level graphs, and serialization settings.
- `sarif_sink`, `sarif_stream_sink`, `sarif_file_sink`, `sarif_socket_sink`: concrete `sink` implementations that connect the builder to stderr, files, generic streams, or JSON-RPC-like socket notifications.
- `sarif_location_manager` and `worklist_item`: lazily manage related locations and include-chain relationships without recursion.
- `sarif_result`, `sarif_location`, `sarif_code_flow`, `sarif_thread_flow`, and `sarif_thread_flow_location`: model SARIF result/code-flow structure for normal diagnostics and execution paths.
- `sarif_property_bag`, `sarif_graph`, `sarif_node`, `sarif_edge`: wrappers over JSON objects for SARIF-specific property bags and graph serialization.
- `sarif_serialization_format_json` and `sarif_generation_options`: separate output encoding from semantic generation policy.

## Control Flow
- Sink initialization (`init_sarif_stderr`, `init_sarif_file`, `init_sarif_stream`, `make_sarif_sink`) builds a SARIF sink, updates its printer, and registers it on the diagnostics context.
- During emission, `sarif_sink::on_report_diagnostic` delegates to `sarif_builder::on_report_diagnostic`.
- `sarif_builder::on_report_diagnostic` formats the message text, special-cases ICE diagnostics into invocation notifications with optional backtraces, and otherwise creates a top-level `sarif_result` or appends nested diagnostics to the current group.
- `make_result_object` populates rule id, taxa/CWE metadata, level, message, locations, optional code flows from `paths::path`, optional graphs, and fix-it hints.
- `make_location_object` converts `rich_location`, secondary ranges, labels, include chains, and logical locations into SARIF locations and worklist entries.
- `end_group()` flushes the current result after processing deferred include-chain and related-location work.
- Final flushing builds the top-level SARIF log and hands it to the selected serializer; the socket variant instead emits per-result JSON-RPC notifications in `on_end_group()`.

## Dependencies
- Pulls in a wide slice of diagnostics infrastructure: metadata, digraphs, paths, buffering, logging, logical locations, client data hooks, diagrams, pretty-printing, JSON, line maps, backtrace, demangling, XML helpers, and selftest headers.
- Uses OS socket APIs conditionally for Unix-domain socket output.

## Integration Points
- Consumes `paths.h` abstractions to build SARIF `codeFlows` and event links.
- Consults `client_data_hooks` for logical locations and invocation/result property extensions.
- Uses `metadata` for CWE tagging, custom SARIF properties, and diagnostic graphs.
- Interacts with `output_file`, `sink.h`, `text_sink`, and `context` to fit into the general diagnostics backend system.
- The file also embeds selftest-oriented helper usage through the included selftest headers and local test functions outside the excerpted main flow.

## Risks
- The file is large and stateful; grouping bugs can strand `m_cur_group_result`, which is why `sarif_sink` asserts that no pending result remains at destruction.
- Worklist-driven related-location logic is subtle; broken deduplication or relationship creation can corrupt include chains or duplicate secondary locations.
- Socket output explicitly notes incomplete partial-write handling.
- There is version-sensitive behavior, especially around SARIF 2.2 prerelease support for notification related locations.
- Many branches rely on external data invariants from line maps, logical-location managers, metadata hooks, and pretty-printer token streams.

## Test/Build Signals
- The file includes selftest headers and contains internal test hooks/signatures, indicating direct checked-build coverage exists nearby.
- Heavy use of `gcc_assert`, `gcc_unreachable`, and structured builders suggests checked builds are important for catching schema and state errors.
- The implementation documents known SARIF limitations inline, which serves as a build-time and review-time signal for incomplete feature coverage.
