# Research: sources/cmake/Source/CPack/cmCPackLog.cxx

## Purpose
This file implements CPack's logging sink, routing tagged messages to stdout/stderr and optionally to a dedicated log stream or file while also propagating error state into `cmSystemTools`.

## Important APIs/Data Structures
- `cmCPackLog::SetLogOutputStream` and `SetLogOutputFile` control the auxiliary persistent log destination.
- `Log(int tag, char const* file, int line, char const* msg, size_t length)` is the central formatter/router.
- Internal state tracks verbosity/debug/quiet flags, newline state, last tag, output/error prefixes, and optional owned log stream.

## Control Flow
- Construction defaults the primary output streams to `std::cout` and `std::cerr`.
- `SetLogOutputFile` replaces any owned stream with a `cmGeneratedFileStream`, then keeps `LogOutput` null if opening fails.
- `Log(...)` derives display behavior from tag bits plus `Verbose`, `Debug`, and `Quiet` settings; it optionally prefixes file/line or tag markers; then writes to the auxiliary log stream and/or console streams.
- Any message tagged `LOG_ERROR` calls `cmSystemTools::SetErrorOccurred()`, making logging part of control flow for the broader packaging pipeline.

## Dependencies
- Uses `cmGeneratedFileStream` for owned file logging.
- Uses `cmSystemTools` only for global error propagation.
- Uses standard iostreams for default output sinks.

## Integration Points
- This logger is injected into generators and the generator factory, so nearly all CPack diagnostics flow through this implementation.
- The file/line arguments passed by `cmCPackLogger` and `cmCPack_Log` macros are consumed here to build human-readable debug diagnostics.

## Risks
- `LOG_OUTPUT` contributes the string `"VERBOSE"` to the auxiliary tag string, which looks inconsistent with the actual tag semantics and may confuse log parsing.
- `NewLine` is only reset to `true`; there is no explicit false transition here, so prefixing behavior depends on assumptions about message chunking.
- `VerboseOff`, `DebugOff`, and `QuietOff` in the header all call `Set* (true)`, so callers relying on those convenience APIs would observe incorrect behavior even though the implementation itself is straightforward.

## Test/Build Signals
- Easy runtime validation points include prefix behavior, quiet/debug/verbose gating, log-file creation, and error flag propagation after `LOG_ERROR`.
- Because this file has minimal dependencies, logging regressions are more likely behavioral than build-related.
