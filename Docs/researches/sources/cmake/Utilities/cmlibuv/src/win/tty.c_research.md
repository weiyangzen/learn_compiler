# Research: sources/cmake/Utilities/cmlibuv/src/win/tty.c

## Purpose
This file implements the Windows TTY backend for libuv. It handles console initialization, input-mode switching, raw and line-buffered reads, UTF-8/UTF-16 conversion, ANSI/VT100 escape parsing and emulation, cursor/screen control, resize detection, shutdown, and close behavior.

## Important APIs/data structures
- Global console state: `uv__tty_console_handle_out`, `uv__tty_console_handle_in`, saved input mode, virtual window geometry, resize event HANDLE, and `uv_tty_output_lock`.
- `uv_tty_t`: per-handle state split into readable (`tty.rd`) and writable (`tty.wr`) substructures, including read buffers, pending raw read wait HANDLEs, UTF-8 decoder state, ANSI parser state, saved cursor state, and mode flags.
- Initialization/control entry points: `uv__console_init()`, `uv_tty_init()`, `uv_tty_set_mode()`, `uv_tty_get_winsize()`, `uv_tty_reset_mode()`, `uv_tty_set_vterm_state()`, `uv_tty_get_vterm_state()`.
- Read path helpers: `uv__tty_queue_read_raw()`, `uv__tty_queue_read_line()`, `uv__tty_queue_read()`, `uv_process_tty_read_raw_req()`, `uv_process_tty_read_line_req()`, `uv__tty_read_start()`, `uv__tty_read_stop()`, `uv__cancel_read_console()`.
- Write/render helpers: `uv__tty_write_bufs()`, `uv__tty_emit_text()`, `uv__tty_move_caret()`, `uv__tty_clear()`, `uv__tty_set_style()`, `uv__tty_save_state()`, `uv__tty_restore_state()`, `uv__tty_set_cursor_visibility()`, `uv__tty_set_cursor_shape()`, `uv__tty_reset()`.

## Control flow
- `uv__console_init()` opens `CONOUT$` and `CONIN$`, captures initial console geometry and input mode, initializes the output semaphore, and launches the resize-monitor thread infrastructure.
- `uv_tty_init()` resolves the CRT fd to a Windows HANDLE, duplicates stdio handles 0-2 to make them close-safe, determines whether the handle is console input or output, captures default style/virtual-window state for outputs, and then initializes the stream/connection base state.
- Read setup in `uv__tty_read_start()` marks the handle active, reuses a pending read if one already exists, or queues either raw-input waits or line-buffered `ReadConsole` work through `uv__tty_queue_read()`.
- `uv__tty_read_stop()` clears reading state and cancels pending reads differently by mode: raw mode injects a console event to wake the wait, while cooked mode coordinates `uv__cancel_read_console()` to trap and interrupt `ReadConsole`.
- Raw and line completion handlers decode console input records, convert key events into UTF-8 or VT100 sequences, and route the resulting buffers into the user `read_cb`.
- Write submission is synchronous in `uv__tty_write()`: it increments request bookkeeping, runs `uv__tty_write_bufs()`, stores success/error into the request, and posts the request back to the loop for callback delivery.
- `uv__tty_write_bufs()` is the core renderer. It serializes all console output through `uv_tty_output_lock`, decodes UTF-8, normalizes end-of-line handling, and either passes ANSI sequences through directly when virtual terminal mode is supported or interprets them in software by calling cursor/style/screen helper functions.
- Resize support runs through background threads that monitor console layout changes and dispatch `SIGWINCH` via `uv__signal_dispatch()` when width/height actually change.
- Close/shutdown paths stop reads, close the owned descriptor/HANDLE, clear readability/writability flags, and use `uv__tty_endgame()` once pending requests have drained.

## Dependencies
- Shared libuv internals: `stream-inl.h`, `req-inl.h`, `handle-inl.h`, pending-request insertion, signal dispatch, semaphores, mutexes, and loop active-count bookkeeping.
- Win32 console APIs: `ReadConsole`, `WriteConsoleW`, console mode APIs, screen-buffer APIs, input record APIs, cursor/style APIs, and accessibility/event hooks for resize monitoring.
- Windows synchronization and threadpool primitives for async read cancellation and resize watching.

## Integration points
- Selected by `stream.c` for generic TTY read/write/shutdown operations.
- Uses `signal.c` to emit `SIGWINCH` on console resize.
- Shares process-global console rendering state across all TTY output handles, so multiple `uv_tty_t` instances coordinate through shared locks and virtual-window metadata.
- Vterm support detection influences whether ANSI escapes are emulated locally or passed through to the host console.

## Risks
- The file is state-heavy and highly shared; global console state, per-handle parser state, and asynchronous cancellation paths must remain consistent under concurrent reads/writes.
- Read cancellation for line mode intentionally manipulates console input and saved screen state, which is fragile and tightly coupled to Windows console behavior.
- ANSI emulation is partial by design; unsupported escape sequences are ignored or consume state until a terminator, so compatibility depends on the application’s terminal expectations.
- Output is effectively synchronous under a global semaphore, which simplifies correctness but can become a contention point.

## Test/build signals
- Build signals: large Windows-only surface depending on console, event-hook, and accessibility APIs plus internal signal support.
- High-value tests include raw vs normal mode reads, cancellation while blocked in `ReadConsole`, UTF-8 decoding edge cases, ANSI style/cursor commands, resize-triggered `SIGWINCH`, stdio-handle duplication, and reset-mode cleanup on process exit.
