# Research: sources/cmake/Source/cmConfigureLog.cxx

## Purpose
Implements structured configure-time event logging to `CMakeConfigureLog.yaml`. The file creates YAML event streams, emits backtraces and in-progress check stacks, and serializes scalar, list, map, and text-block payloads with enough escaping to keep the log parseable.

## Important APIs And Data Structures
Key methods are the constructor, `EnsureInit()`, `BeginEvent()`, `EndEvent()`, `BeginObject()`, `BeginArray()`, and the overloaded `WriteValue(...)` helpers. Internal state includes `LogDir`, `LogVersions`, `Stream`, `Indent`, `Opened`, and a JSON `StreamWriter` used as a string encoder inside YAML output. `WriteBacktrace()` and `WriteChecks()` pull contextual metadata from `cmMakefile` and `cmake`.

## Control Flow
Construction guarantees the latest log version is always enabled and builds the JSON string encoder. `EnsureInit()` lazily opens the YAML file in append mode, emits a document start marker, and opens the root `events` object. `BeginEvent()` then starts an array entry, increases indentation, writes the event kind, backtrace, and any active check stack. Value writers emit YAML lines directly, while `WriteLiteralTextBlock()` handles multiline text with explicit escaping rules for control characters, backslashes, and invalid UTF-8/C1 control bytes. Destruction closes the final object and appends the YAML document terminator.

## Dependencies
The file depends on `cmMakefile`, `cmake`, `cmListFileCache`, `cm_utf8`, `cmSystemTools`, `cmRange`, and third-party JSON writer support from `cm3p/json/writer.h`. It uses `cmsys::ofstream` for file output.

## Integration Points
`cmConfigureLog` is a utility owned elsewhere in the configure pipeline, but this file shows it integrating tightly with makefile backtraces and the global "check in progress" stack held by `cmake`. The YAML format appears intended for machine-readable configure diagnostics while still being human-inspectable.

## Risks
The writer manually manages indentation and YAML structure, so missing `Begin...`/`End...` symmetry would corrupt the log. It also combines JSON string encoding for scalars with hand-written YAML block formatting for text blocks; that hybrid approach is practical but subtle. `WriteTextBlock` is declared in the header but not implemented in this file, which means behavior for that API is defined elsewhere or currently missing.

## Test/Build Signals
Assertions guard indentation underflow and repeated initialization assumptions. Runtime signals include file creation/opening, version gating through `IsAnyLogVersionEnabled()`, and deterministic document delimiters (`---` and `...`). The escaping logic is a strong candidate for log-format tests because it deliberately handles CR, LF, tabs, backslashes, UTF-8, and raw control bytes differently.
