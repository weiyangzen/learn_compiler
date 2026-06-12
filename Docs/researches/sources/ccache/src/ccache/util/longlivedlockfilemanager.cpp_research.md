# Research: sources/ccache/src/ccache/util/longlivedlockfilemanager.cpp
## Purpose
This file implements the background keepalive loop for long-lived lock files. It periodically touches `.alive` marker files so other processes do not break legitimate locks as stale.

## Important APIs/Data Structures
The main behaviors are the destructor, `register_alive_file`, `deregister_alive_file`, and the private `start_thread`. The thread wakes every `k_keep_alive_interval` (500 ms) and iterates the registered file set.

## Control Flow
Registration starts the background thread on first use, then inserts the file path into `m_alive_files`. The thread waits until the next wake time or stop notification, calls `set_timestamps` on each alive file, and loops. Destruction sets `m_stop`, notifies the condition variable, and joins the thread.

## Dependencies
It depends on `file.hpp` for `set_timestamps`, `filesystem.hpp`, and `logging.hpp` for lifecycle diagnostics. Timing relies on `<chrono>`.

## Integration Points
`LockFile` delegates long-lived lock liveness to this manager after acquisition. The module therefore sits directly in the stale-lock protocol.

## Risks
There is no per-file error handling around `set_timestamps`, so failures to refresh liveness are silent here and may surface later as broken locks. Timing granularity is fixed and may matter on slow or unusual filesystems.

## Test/Build Signals
The implementation is disabled on Windows with preprocessor guards. Runtime coverage should confirm thread start/stop sequencing and timestamp refresh behavior.
