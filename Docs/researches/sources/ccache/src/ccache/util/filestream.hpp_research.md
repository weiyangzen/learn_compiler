# Research: sources/ccache/src/ccache/util/filestream.hpp
## Purpose
`util::FileStream` is the FILE*-level counterpart to `util::Fd`. It wraps `FILE*` with move-only ownership so stdio-based paths can still get deterministic cleanup.

## Important APIs/Data Structures
The class tracks `FILE* m_file` and `bool m_owned`. Constructors allow wrapping an external `FILE*` without ownership or opening a path directly. `open`, `close`, boolean conversion, and `get`/`operator*` expose the underlying stream.

## Control Flow
`open()` first closes any owned stream, then calls `fopen` on the normalized path string. `close()` only calls `fclose` when the wrapper owns the stream. Move construction and assignment transfer both pointer and ownership bit, then null out the source.

## Dependencies
It depends on `noncopyable.hpp`, `path.hpp`, and `<cstdio>`. `util::pstr` is used to marshal `std::filesystem::path` to a C string portably.

## Integration Points
`logging.cpp` uses `FileStream` for the process-wide logfile handle, and `dump_log` uses it for writing buffered debug output. Any other legacy stdio user in ccache can share the wrapper.

## Risks
The wrapper deliberately supports non-owned streams, so callers must understand ownership mode. Move assignment does not close the current stream first, so safe usage assumes the target is empty or intentionally discarded.

## Test/Build Signals
The file is header-only. Build correctness depends on platform path conversion through `util::pstr`, especially on Windows where `std::filesystem::path` may not be backed by `char`.
