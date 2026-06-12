# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_add_filter_program.c

## Purpose
This file implements a generic libarchive write filter that pipes archive output through an external program. It also provides the reusable process-management helpers used by other filter files when they fall back to command-line compressors.

## Important APIs/Data Structures
- `archive_write_add_filter_program(struct archive *, const char *cmd)`: creates a user-visible "program" filter.
- Legacy adapter: `archive_write_set_compression_program(...)` for older API versions.
- `struct archive_write_program_data`: stores child process handles, stdin/stdout descriptors, an output relay buffer, and the program name.
- `struct private_data`: wraps `archive_write_program_data`, the command string, and a human-readable description.
- Public helper set for other filters: `__archive_write_program_allocate`, `__archive_write_program_free`, `__archive_write_program_open`, `__archive_write_program_write`, `__archive_write_program_close`.
- Internal I/O helper: `child_write(...)`.

## Control Flow
`archive_write_add_filter_program()` allocates filter state, duplicates the command string, prepares a description like `Program: <cmd>`, and installs open/write/close/free callbacks. `open()` launches the child process through `__archive_create_child()` and creates an internal relay buffer. During writes, `__archive_write_program_write()` loops until all caller bytes are consumed, delegating to `child_write()`. That helper writes into the child's stdin, drains the child's stdout when backpressure or nonblocking conditions occur, and forwards drained output to `f->next_filter`. `close()` closes child stdin, drains remaining stdout to the next filter, waits for child termination with `waitpid`, and reports any abnormal shutdown as fatal. `free()` releases duplicated strings, archive strings, child buffer memory, and the program-data block.

## Dependencies
- Platform interfaces: `write`, `read`, `close`, `fcntl`, `waitpid`, errno handling, and Windows-vs-POSIX child handle typing.
- Libarchive internals: `__archive_write_allocate_filter`, `__archive_write_filter`, `archive_string_*`, `archive_set_error`, and `filter_fork.h` child-process helpers.
- API compatibility gate: `ARCHIVE_VERSION_NUMBER < 4000000` for the legacy setter.

## Integration Points
- User-facing program filter registers as `ARCHIVE_FILTER_PROGRAM`.
- Other compressor files call the `__archive_write_program_*` helpers instead of reimplementing process orchestration.
- Output is streamed into `f->next_filter`, so an external process can sit anywhere a normal compression filter would.
- Error strings propagate through the archive object, which lets callers distinguish launch, write, read, and close failures.

## Risks
- External programs introduce environment dependence: PATH resolution, executable availability, shell semantics inside `__archive_create_child`, and child exit codes all matter.
- The child relay loop must handle nonblocking I/O and half-closed pipes correctly; mistakes can deadlock or truncate output.
- Errors from the child are surfaced only indirectly through I/O failure or nonzero exit status.
- The code assumes a streaming stdout-producing child; programs that buffer heavily or behave interactively may not fit this contract.

## Test/Build Signals
- Build signal: this file depends on process-launch support from `filter_fork.h` and platform pipe primitives.
- Runtime signal: allocation failures and launch failures return `ARCHIVE_FATAL`; abnormal child exit during close also becomes fatal.
- Reuse signal: since multiple fallback compressors depend on these helpers, regressions here have cross-cutting impact beyond the explicit `program` filter.
- Compatibility signal: the legacy setter first clears existing filters, then reuses the add-filter path, so tests should cover both entry points if old APIs remain enabled.
