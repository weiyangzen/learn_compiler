# Research: sources/gcc/gcc/errors.h

## Purpose
`errors.h` declares the lightweight error-reporting API used by GCC generator programs. It provides the small shared interface for emitting warnings/errors, terminating on fatal conditions, trimming file names for internal diagnostics, and exposing the minimal global state needed by callers.

## Important APIs/data structures
- Declared functions are `warning`, `error`, `fatal`, `internal_error`, and `trim_filename`.
- Exported globals are `have_error` and `progname`.
- The declarations carry attributes such as `ATTRIBUTE_PRINTF_1`, `ATTRIBUTE_NORETURN`, and `ATTRIBUTE_COLD`, documenting formatting expectations and control-flow behavior.
- There are no structs or classes in this header; the interface is intentionally procedural.

## Control flow
- The control model implied by the API is straightforward: callers report recoverable issues with `warning` or `error`, observe `have_error` if needed, and use `fatal` or `internal_error` for immediate termination.
- `trim_filename` exists to normalize source path display before an internal error is surfaced.
- Because `fatal` and `internal_error` are declared `ATTRIBUTE_NORETURN`, callers can rely on them as terminating branches in control-flow-sensitive code.

## Dependencies
- The header assumes GCC attribute macros are already visible from earlier core headers.
- The comments state the interface is suitable for generator programs and cannot fully use standard GCC-format checking semantics because extended specifiers may exist in some consumers.

## Integration points
- Generator binaries include this header to gain a consistent diagnostic surface without pulling in the full compiler diagnostic subsystem.
- The exported `progname` contract lets each binary control its diagnostic prefix centrally.
- `have_error` provides a shared state bit for multi-step generators that want to accumulate nonfatal errors before deciding whether to abort output generation.

## Risks
- The interface is intentionally global and process-wide, so it is not structured for concurrency or independent diagnostic contexts.
- The comments indicate a tension between desired `ATTRIBUTE_PRINTF` checking and support for extended format specifiers; consumers that diverge from ordinary `printf` conventions need discipline.
- Because the API is minimal, callers needing rich location-aware diagnostics must use different infrastructure.

## Test/build signals
- There are no tests or inline checks in the header.
- Build-time breakage would be obvious because many generator-style components depend on these declarations and attributes matching the implementation.
