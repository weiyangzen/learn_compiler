# Research: sources/gcc/gcc/collect-utils.cc

## Purpose
`collect-utils.cc` provides the shared process-execution and cleanup layer used by `collect2`-style tools such as the linker wrapper and LTO wrapper. It owns signal handling, response-file generation for `@file` argument passing, subprocess launch/wait behavior via `pex`, and a guarded cleanup path that delegates tool-specific file deletion back to the caller.

## Important APIs/data structures
- Global execution flags exposed through the companion header: `debug`, `verbose`, `save_temps`, and `dumppfx`.
- `notice(const char *, ...)` prints non-fatal user-facing messages.
- `fatal_signal(int)` and `setup_signals()` manage abnormal termination cleanup.
- `collect_execute(...)` is the core subprocess launcher. It optionally emits a response file, logs the command when verbose/debug is enabled, and invokes the child through `pex_run`.
- `collect_wait(...)` and `do_wait(...)` wrap `pex_get_status`, convert signals/exits into diagnostics, and remove response files when appropriate.
- `fork_execute(...)` is a convenience wrapper that runs a command and immediately waits for it.
- `utils_cleanup(bool)` is the one-shot cleanup gate; it defers actual tool-specific deletion to `tool_cleanup(bool)` implemented by the embedding tool.
- `response_file` is private state tracking the temporary `@file` currently associated with a launched subprocess.

## Control flow
- Tools initialize `debug`/`verbose`/`save_temps` and then call `setup_signals()` early so SIGINT/SIGTERM/SIGSEGV-like exits route through `fatal_signal`.
- Normal subprocess flow goes through `collect_execute(...)`. If `use_atfile` is enabled, the function serializes argv content into a temporary file, rewrites the invocation as `argv0 @response_file`, and then launches the child with `pex_run`.
- Completion flows through `collect_wait(...)`, which frees the `pex_obj`, deletes the response file unless `save_temps` is set, and converts signaled/nonzero child exits into GCC fatal diagnostics or integer exit codes.
- `do_wait(...)` is the strict variant used when any nonzero exit must abort immediately.
- On fatal signals, `fatal_signal` restores the default handler, calls `utils_cleanup(true)`, and then re-raises the same signal so the process terminates with its native effect.
- Cleanup is idempotent: `utils_cleanup` uses a static `cleanup_done` flag to avoid recursive or duplicate deletion when cleanup itself triggers errors.

## Dependencies
- GCC runtime support: `diagnostic.h` for `fatal_error`, `intl.h` for translation, and GCC temp-file/string helpers such as `make_temp_file`, `concat`, and `writeargv`.
- Process execution depends on the `pex` API (`pex_init`, `pex_run`, `pex_get_status`, `pex_free`).
- OS interactions include `signal`, `kill`, `unlink`, `strsignal`, and wait-status macros like `WIFSIGNALED` and `WCOREDUMP`.
- The file delegates tool-specific deletion policy to external symbols defined by consumers: `tool_name`, `tool_cleanup(bool)`, and `maybe_unlink(const char *)`.

## Integration points
- `collect2.cc` is the primary consumer, using this file for all linker, compiler, `nm`, `ldd`, `strip`, and `lto-wrapper` subprocesses.
- Any collect-style tool can reuse this utility layer by defining the required external hooks from `collect-utils.h`.
- Response-file behavior is integrated with caller-provided `dumppfx`, `save_temps`, and suffix strings so the wrapper can preserve or clean temporary files according to upper-level driver policy.

## Risks
- The module uses a single global `response_file`; overlapping subprocess launches in a concurrent design would race and corrupt cleanup behavior.
- Signal cleanup intentionally avoids translation-heavy output, but the broader cleanup chain still depends on caller code being safe enough after a signal-triggered interruption.
- If `tool_cleanup(bool)` or `maybe_unlink` mishandle partially created files, `utils_cleanup` can leave stale temp artifacts or remove the wrong outputs.
- `collect_execute` assumes `argv[0]` exists when `use_atfile` is enabled; callers that violate that contract will misbehave before the later null-program check.

## Test/build signals
- This file is build-coupled to GCC's `pex` and diagnostic infrastructure, not a standalone utility.
- Good integration signals are command echoing under `verbose/debug`, correct `@file` deletion/preservation under `save_temps`, and correct propagation of child exit statuses and signals.
- Signal behavior and cleanup idempotence are important regression surfaces because `collect2` relies on temporary-file hygiene even during interrupted links.
