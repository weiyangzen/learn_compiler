# Research: sources/ccache/src/ccache/core/atomicfile.hpp

## Purpose
`atomicfile.hpp` declares `core::AtomicFile`, a small RAII wrapper for atomic file replacement used by ccache when it must avoid exposing partially written files.

## Important APIs/data structures
- `class AtomicFile`
  - `enum class Mode { binary, text };`
  - constructor/destructor
  - `FILE* stream()`
  - `write(std::string_view)`
  - `write(std::span<const uint8_t>)`
  - `flush()`
  - `commit()`
- Private state:
  - `m_path`
  - `m_tmp_path`
  - `FILE* m_stream`

## Control flow
- Callers construct the object with a destination path and mode, write through the provided methods or raw `FILE*`, and must call `commit()` to publish the new contents.
- If `commit()` is not called, destruction cleans up the temporary file instead of replacing the destination.

## Dependencies
- Uses standard `cstdio`, `cstdint`, `filesystem`, `span`, and `string_view`.
- Lives under `namespace core`.

## Integration points
- Serves as the safe-write primitive for config and potentially cache/result metadata files.
- The exposed `stream()` method lets callers integrate with APIs that need a raw `FILE*`, while still using atomic commit semantics.

## Risks
- Exposing `FILE*` via `stream()` gives callers enough rope to bypass higher-level invariants if they mix buffering or close the stream manually.
- The API contract depends on callers understanding that `commit()` is mandatory for persistence.

## Test/build signals
- Signature stability matters because multiple subsystems may rely on both the high-level write methods and raw-stream access.
- Tests should verify lifetime/commit semantics, especially when exceptions occur before commit.
