# Research: sources/ccache/src/ccache/core/atomicfile.cpp

## Purpose
`atomicfile.cpp` implements atomic replacement file writes for ccache. It writes data to a temporary sibling file, flushes/closes it, and renames it into place only on explicit commit, preventing partially written cache/config artifacts from becoming visible.

## Important APIs/data structures
- `AtomicFile::AtomicFile(const fs::path& path, Mode mode)`: creates a temporary file and opens a `FILE*` stream.
- `~AtomicFile()`: closes and deletes the temp file if `commit()` was not called.
- `write(std::string_view)`, `write(std::span<const uint8_t>)`, `flush()`, `commit()`.
- Uses `util::TemporaryFile::create`, `fdopen`, `fwrite`, `fflush`, `fclose`, `fs::rename`, and `util::remove`.

## Control flow
- Constructor creates a temporary file near the destination path and converts the file descriptor into a text or binary `FILE*`.
- `write` overloads push bytes to the stream and throw `core::Error` on short writes.
- `flush` calls `fflush` and throws on error.
- `commit` closes the stream, clears `m_stream`, and renames the temp file over the target path. Close or rename failure throws and attempts temp-file cleanup.
- Destructor is intentionally conservative: if `commit` never happened, it closes and removes the lingering temp file without throwing.

## Dependencies
- Includes `atomicfile.hpp`, `core/exceptions.hpp`, and utility headers for assertions, expected-value handling, file removal, filesystem rename, formatting, and temporary file creation.

## Integration points
- `config.cpp:set_value_in_file` uses `AtomicFile` for safe config edits.
- Other cache-writing paths can reuse it when they need all-or-nothing replacement semantics.

## Risks
- `commit` is explicit; forgetting to call it silently discards written data in the destructor.
- The implementation assumes rename-based atomicity provided by the underlying filesystem semantics for the temp file’s location.
- Mixing `FILE*` buffered I/O with external file-descriptor operations would be risky, though this file keeps ownership local.

## Test/build signals
- Ideal unit/integration tests cover successful commit, destructor cleanup without commit, write/flush error propagation, and rename failure handling.
- Build-wise, the file is simple and mostly depends on libc/POSIX-compatible file APIs plus project utilities.
