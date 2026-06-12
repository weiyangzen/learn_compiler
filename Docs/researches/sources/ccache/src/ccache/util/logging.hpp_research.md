# Research: sources/ccache/src/ccache/util/logging.hpp
## Purpose
This header exposes ccache’s process-wide logging API and the `BulkLogger` helper for amortized multi-line logging with a reused timestamp prefix and shared locks.

## Important APIs/Data Structures
Key entry points are `init`, `enabled`, `log`, and `dump_log`. The `LOG` and `BULK_LOG` macros gate formatting work on `enabled()`. `BulkLogger` owns a `std::unique_lock<std::mutex>`, an optional `FileLock`, and a cached prefix buffer.

## Control Flow
The header steers control flow mainly through macros: message formatting only happens if logging is enabled. `BulkLogger` promises reuse of the same prefix across multiple writes, which affects how bulk log output groups temporally.

## Dependencies
It depends on `filelock.hpp`, fmtlib headers, `<filesystem>`, `<mutex>`, and `<optional>`. The file is an interface surface over the implementation in `logging.cpp`.

## Integration Points
Most util modules in this subset call `LOG(...)` for diagnostics. `BulkLogger` is the intended integration point for high-volume multi-line operations that need both in-process and cross-process serialization.

## Risks
Because logging is global, initialization order matters and the API assumes `init` is called once before use. Macro-based logging also means side effects inside arguments would only occur when enabled.

## Test/Build Signals
The header’s behavior is exercised transitively by any build that enables logging. `BulkLogger` also signals that the implementation must coordinate a mutex and file lock together.
