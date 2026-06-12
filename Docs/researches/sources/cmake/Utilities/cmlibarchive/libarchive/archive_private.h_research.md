# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_private.h

## Purpose
Defines libarchive's core internal object model, magic/state validation machinery, and a small set of utility declarations shared across the library.

## Important APIs/data structures
- Magic constants for write, read, write-disk, read-disk, and match archive objects.
- State constants such as `ARCHIVE_STATE_NEW`, `ARCHIVE_STATE_HEADER`, `ARCHIVE_STATE_DATA`, and `ARCHIVE_STATE_FATAL`.
- `struct archive_vtable`: virtual dispatch table for read/write/filter operations.
- `struct archive`: common base object storing magic/state, vtable, format metadata, error state, codepage state, and read-data buffering fields.
- `archive_check_magic` macro backed by `__archive_check_magic`.
- Utility declarations: `__archive_errx`, `__archive_ensure_cloexec_flag`, temp-file helpers, `__archive_clean`, `__archive_reset_read_data`, and literal macros.

## Control flow
This header mostly defines invariants rather than executing code. Callers embed `struct archive` as the first field in concrete archive objects, initialize the magic/state, and use `archive_check_magic` at API boundaries to reject invalid object types or lifecycle misuse. Runtime dispatch happens through the vtable function pointers defined here.

## Dependencies
- Optional `<iconv.h>`.
- Public `archive.h` plus internal string support from `archive_string.h`.
- Compiler attributes for noreturn/unused annotations.

## Integration points
Nearly every nontrivial libarchive module depends on this header. It is the common contract for object layout, error handling, lifecycle state transitions, and polymorphic dispatch.

## Risks
Because `struct archive` is embedded and shared widely, layout changes are high-risk ABI and correctness events. The state machine is enforced manually via magic/state checks, so any caller that forgets to update state transitions can produce confusing fatal errors. The vtable surface is broad and tightly couples disparate archive subsystems.

## Test/build signals
The strongest signal is broad library test coverage across read, write, disk, and match code paths. Unit tests that intentionally misuse APIs can confirm `archive_check_magic` catches lifecycle and type errors as expected.

