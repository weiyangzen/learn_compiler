# Research: sources/cmake/Source/cmMakefileProfilingData.cxx

## Purpose
Implements lightweight profiling output for makefile-related work by writing Chrome-trace-style JSON events. It records begin/end event pairs and offers an RAII helper that guarantees `StopEntry()` on scope exit.

## Important APIs/data structures
- Core class: `cmMakefileProfilingData`.
- Methods: constructor, destructor, `StartEntry`, `StopEntry`.
- Nested helper: `cmMakefileProfilingData::RAII` with move support and destructor-driven stop semantics.
- Persistent state: `cmsys::ofstream ProfileStream` and `std::unique_ptr<Json::StreamWriter> JsonWriter`.

## Control flow
- Constructor opens the output file, creates the JSON writer, throws if the stream cannot be opened, and writes the opening `[` for an event array.
- `StartEntry` checks stream health, appends commas when needed, builds a `"B"` event with category/name/timestamp/pid/tid, optionally moves `args` into JSON, and writes it.
- `StopEntry` writes a matching `"E"` event with timestamp and process metadata.
- Destructor attempts to close the JSON array with `]` and reports errors instead of throwing.
- The `RAII` helper starts profiling in its constructor and stops profiling in destructor or move assignment cleanup.

## Dependencies
- Uses JsonCpp value/writer classes, `cmsys::SystemInformation` for process id, `std::chrono::steady_clock` for timestamps, and `cmSystemTools::Error` for failure reporting.

## Integration points
- Intended for callers that want scoped profiling without manual balanced begin/end calls.
- The JSON schema matches trace-event style consumers that expect `"ph": "B"` and `"ph": "E"` records.

## Risks
- Output is only best-effort after stream failure; later events are silently skipped once `good()` becomes false.
- Timestamps use `steady_clock`, which is good for monotonicity but not wall-clock correlation.
- The file format depends on correct begin/end pairing by callers or RAII ownership moves.

## Test/build signals
- Good signals are a valid JSON array, comma placement after multiple entries, preserved optional `args`, and safe cleanup when moves or exceptions occur.
- Failure-path testing should cover open failures and write failures without propagating exceptions from the destructor.
