# Research: sources/ccache/src/ccache/core/statslog.hpp
## Purpose
Declares the lightweight wrapper around the optional stats-log file.

## Important APIs/Data Structures
- Constructor `explicit StatsLog(const std::filesystem::path& path)`.
- `StatisticsCounters read() const`
- `void log_result(const std::filesystem::path& input_file, const std::vector<std::string>& result_ids)`
- Stores the log path in `m_path`.

## Control Flow
- The header is declarative; actual log parsing/appending lives in the implementation.

## Dependencies
- Depends on `StatisticsCounters`, filesystem paths, strings, and vectors.

## Integration Points
- Used by CLI reporting and by code that wants persistent, append-only result classification history.

## Risks
- The class is just a path wrapper, so validation and concurrency behavior are entirely an implementation concern.

## Test/Build Signals
- Inline constructor keeps build-time coupling minimal and makes fixture setup straightforward in tests.
