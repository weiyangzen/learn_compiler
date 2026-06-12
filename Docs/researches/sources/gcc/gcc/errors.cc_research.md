# Research: sources/gcc/gcc/errors.cc

## Purpose
`errors.cc` provides a minimal error-reporting implementation for GCC generator/build-time programs rather than the full compiler diagnostic framework. It prints warnings and errors to `stderr`, tracks whether a nonfatal error occurred, trims source file paths for internal-error messages, and provides a `fancy_abort` bridge that formats aborts as internal errors.

## Important APIs/data structures
- Global state consists of `const char *progname` and `int have_error`.
- Publicly useful functions defined here are `warning`, `error`, `fatal`, `internal_error`, and `trim_filename`.
- `fancy_abort` is also implemented here, even though the header excerpt only exposes the other routines.
- There are no complex classes or containers; all behavior is built around `va_list`, `fprintf`/`vfprintf`, and `exit`.

## Control flow
- `warning` prefixes messages with `<progname>: warning:`, emits the formatted body, and returns.
- `error` prefixes with `<progname>:`, prints the message, sets `have_error = 1`, and returns so the caller can continue.
- `fatal` and `internal_error` both print formatted messages and terminate immediately via `exit (FATAL_EXIT_CODE)`, with `internal_error` adding an `Internal error:` label.
- `trim_filename` compares an incoming file path against `__FILE__`, skips the common prefix, then rewinds to the previous directory separator so callers can display a shorter tail path.
- `fancy_abort` feeds `func`, the trimmed file path, and the line number into `internal_error`, so the abort path always terminates.

## Dependencies
- The file conditionally includes either `config.h` plus `GENERATOR_FILE` setup or `bconfig.h`, then includes `system.h` and `errors.h`.
- It relies on libc stdio/varargs support made available through GCC's system wrappers.
- `trim_filename` depends on `IS_DIR_SEPARATOR`, and terminating paths depend on `FATAL_EXIT_CODE`.

## Integration points
- Generator tools are expected to set `progname` from `argv[0]` early in `main`, then use these routines for user-visible diagnostics.
- Callers can inspect `have_error` after processing to decide whether to continue generating output or exit with failure.
- `fancy_abort` provides the expected abort hook for build-time components that want compact internal-error reporting without the full diagnostics subsystem.
- The file-level comment explicitly states that full compiler diagnostics live elsewhere, so this implementation is intentionally a reduced integration target for generator-style programs.

## Risks
- `progname` is a required precondition but is not validated. If callers forget to initialize it, messages will print an invalid prefix.
- This implementation is intentionally simple: no rich locations, no warning classes, no option control, and no recovery context. Using it in full compiler paths would lose diagnostic fidelity.
- `trim_filename` is deliberately narrow for generator programs and explicitly does not handle subdirectory cases as generally as the compiler-side implementation.
- The functions are varargs-based and rely on correct format strings from callers.

## Test/build signals
- There are no local selftests.
- The file is small and build-time oriented, so confidence mostly comes from generator programs linking and using it successfully.
- Because the code path is simple and synchronous, failures would likely surface quickly during build-tool execution rather than deep runtime testing.
