# Research: sources/ccache/src/ccache/signalhandler.cpp
## Purpose
Manages fatal-signal handling so ccache can clean up temporary files, optionally terminate/wait for the compiler subprocess, and then re-raise the signal for normal process termination.

## Important APIs/Data Structures
- `SignalHandler` constructor/destructor, static `on_signal`, `block_signals`, `unblock_signals`, and `get_handled_signals`.
- `SignalHandlerBlocker` RAII wrapper temporarily masks handled signals.
- Global state includes `g_the_signal_handler`, `g_fatal_signal_set`, and `k_handled_signals`.

## Control Flow
- Construction installs handlers for `SIGINT`, `SIGTERM`, and optionally `SIGHUP`/`SIGQUIT`, plus ignores `SIGPIPE`.
- `on_signal` restores default handling for the current signal, forwards `SIGTERM` to a live compiler child, unlinks pending temp files via the context, waits for the child if present, and re-sends the signal to self.
- Block/unblock helpers manipulate the process signal mask and are used around compiler spawn/wait transitions.

## Dependencies
- Depends on `Context`, POSIX signal APIs, `waitpid`, `kill`, and assertions.

## Integration Points
- `execute.cpp` uses `SignalHandler::get_handled_signals()` and `SignalHandlerBlocker` to coordinate subprocess spawning with signal safety.
- Context cleanup hooks are invoked from the actual signal handler path.

## Risks
- Uses global singleton state, so only one active `SignalHandler` instance is supported at a time.
- Signal handlers are inherently constrained; this code relies on `Context::unlink_pending_tmp_files_signal_safe()` being safe in that environment.

## Test/Build Signals
- Entire file is POSIX-oriented, while Windows is handled by no-op inline definitions in the header.
- The re-raise pattern and compiler-child forwarding are classic integration-test targets for interrupted compiles.
