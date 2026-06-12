# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_check_magic.c

## Purpose
`archive_check_magic.c` centralizes runtime validation of libarchive handle type and state. It protects internal/public APIs from being called with the wrong archive object or at the wrong phase of the object's lifecycle.

## Important APIs/Data Structures
- Public internal entry point: `__archive_check_magic(struct archive *a, unsigned int magic, unsigned int state, const char *function)`.
- Internal helpers:
  `errmsg()` writes fatal diagnostics directly to stderr;
  `diediedie()` triggers `DebugBreak()` in debug Windows builds and then `abort()`;
  `state_name()`, `archive_handle_type_name()`, and `write_all_states()` format state/type names for diagnostics.
- Uses `struct archive` fields `magic` and `state`, plus magic/state constants from `archive_private.h`.

## Control Flow
- `__archive_check_magic()` first derives a printable handle type from `a->magic`.
- If the handle type is not recognized, it cannot safely recover; it prints a direct programmer-error message and aborts.
- If the handle type is valid but does not match the expected `magic`, it records an error on the archive object, marks the object fatal, and returns `ARCHIVE_FATAL`.
- If the current state is outside the allowed bitmask, it formats both actual and expected states, records an internal error unless already fatal, marks the object fatal, and returns `ARCHIVE_FATAL`.
- Only exact handle-type and allowed-state matches return `ARCHIVE_OK`.

## Dependencies
- Includes `archive_platform.h` and `archive_private.h`.
- Uses platform I/O and process facilities: `write`, `abort`, Windows `DebugBreak()`, plus errno handling around stderr writes.

## Integration Points
- Many internal API entry points in libarchive call `__archive_check_magic()` defensively before doing real work.
- The function is part of the library's contract for surfacing programmer misuse separately from ordinary archive-format failures.

## Risks
- This code intentionally treats some errors as unrecoverable programmer bugs and aborts the process, which is appropriate for internal misuse but severe if called on corrupted pointers.
- State handling depends on accurate maintenance of `a->state` everywhere else in the library; incorrect transitions will turn into fatal internal errors here.

## Test/Build Signals
- Windows debug builds get a debugger breakpoint before aborting.
- The implementation uses direct `write(2, ...)` loops instead of stdio buffering for fatal diagnostics, which is a signal that it is intended to work even in damaged runtime states.
