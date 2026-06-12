# Research: sources/gcc/gcc/libsarifreplay.cc

## Purpose
`libsarifreplay.cc` implements the SARIF replay engine that reads a SARIF v2.1.0 file, validates enough of its structure, and re-emits the serialized diagnostics through `libgdiagnostics`. It separates user-facing replayed diagnostics from control/error diagnostics by carrying two `libgdiagnostics::manager` instances.

## Important APIs/data structures
- `sarif_replay_path(...)` is the public C entry point. It wraps the C++ implementation and enforces non-null arguments at the ABI boundary.
- `read_file(...)` loads the entire SARIF file into memory and reports I/O failures through the control diagnostic manager.
- `make_physical_location(...)` and `make_logical_location_from_jv(...)` translate JSON parser source coordinates and JSON Pointer ancestry into `libgdiagnostics` location objects.
- `enum class status` is the internal status channel for replay phases: success, read failure, malformed JSON, invalid SARIF, and unhandled SARIF.
- `spec_ref`, `object_spec_ref`, and `property_spec_ref` attach SARIF spec section metadata to validation failures, letting the control stream point back to spec clauses.
- `sarif_replayer` is the core dispatcher. It owns the two managers and contains the object-level handlers such as `replay_file`, `emit_sarif_as_diagnostics`, `handle_run_obj`, `handle_result_obj`, `handle_artifact_obj`, `handle_tool_obj`, `handle_thread_flow_object`, `handle_graph_object`, `handle_fix_object`, and location/message helpers.

## Control flow
`sarif_replay_path` constructs a `sarif_replayer` and calls `replay_file`. `replay_file` reads the file, parses JSON with GCC’s JSON infrastructure, and then hands the parsed root value to `emit_sarif_as_diagnostics`. From there the implementation walks SARIF top-down: runs, artifacts, tools, results, locations, code flows/thread flows, graphs, and fixes. Each handler validates required and optional properties, converts them into `libgdiagnostics` objects, and reports structural problems through the control manager while sending successfully reconstructed diagnostics to the output manager.

## Dependencies
- GCC runtime/config headers: `config.h`, `system.h`, `coretypes.h`.
- Diagnostics stack: `libgdiagnostics++.h`, `libgdiagnostics-private.h`, `label-text.h`, `pretty-print.h`.
- Parsing stack: `json-parsing.h`, `json-pointer-parsing.h`.
- Internationalization/spec metadata: `intl.h`, `sarif-spec-urls.def`.
- Public ABI declaration: `libsarifreplay.h`.

## Integration points
- Consumes the ABI declared in `libsarifreplay.h`.
- Produces diagnostics through `diagnostic_manager`/`libgdiagnostics::manager`, so it can plug into GCC-style diagnostic sinks rather than inventing its own renderer.
- Uses GCC JSON value kinds and JSON Pointer tokens, so its logical-location reporting is coupled to GCC’s parser representation.
- Relies on SARIF spec anchor tables to generate richer diagnostics for malformed inputs.

## Risks
- The file is a large handwritten validator/translator; SARIF schema evolution or corner cases can leave handlers incomplete even when the file parses as JSON.
- It reads the whole file into memory, so very large SARIF payloads can increase memory pressure.
- The implementation is intentionally strict about structure in many places; producer variations or partially conforming SARIF may be rejected rather than degraded gracefully.
- The replay pipeline mixes format validation, semantic translation, and rendering concerns in one class, which raises maintenance cost.

## Test/build signals
- Non-null ABI arguments are guarded with `FAIL_IF_NULL`, which aborts immediately on misuse.
- I/O and parse failures are surfaced as control diagnostics rather than silent status codes only.
- The file uses many GCC assertions and `gcc_unreachable()` sites, indicating invariants expected to hold after parser/type checks.
- Build signals are its heavy include set and dependence on GCC JSON/libgdiagnostics internals; breakage in those subsystems will surface here quickly.
