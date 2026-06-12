# Research: sources/cmake/Utilities/cmzlib/gzlib.c

## Purpose
`gzlib.c` implements gzip-layer functionality shared by read and write paths: opening `gzFile` handles, resetting shared state, buffer sizing, seeking/telling/offset queries, EOF/error reporting, and construction of user-visible error messages.

## Important APIs/data structures
- Core internal helpers: `gz_reset()`, `gz_open()`, `gz_error()`, `gz_intmax()`, and Windows CE-only `gz_strwinerror()`.
- Exported APIs: `gzopen()`, `gzopen64()`, `gzdopen()`, `gzopen_w()`, `gzbuffer()`, `gzrewind()`, `gzseek64()`, `gzseek()`, `gztell64()`, `gztell()`, `gzoffset64()`, `gzoffset()`, `gzeof()`, `gzerror()`, `gzclearerr()`.
- Key private state: `gz_state` from `gzguts.h`, especially `mode`, `direct`, `how`, `start`, `seek`, `skip`, `x.pos`, `err`, and embedded `strm`.

## Control flow
- `gz_open()` parses the mode string, configures compression level and strategy flags, decides read vs write vs append mode, saves the path string for later error messages, opens or adopts a file descriptor, records the read start offset, and finishes with `gz_reset()`.
- `gz_reset()` clears common position/error state and chooses the initial read-side mode (`LOOK`) or clears pending write-side reset state.
- `gzbuffer()` allows buffer sizing before the first actual buffer allocation.
- `gzseek64()` normalizes seeks relative to current position, handles cheap forward seeks in raw-copy read mode using `lseek`, rewinds and replays for backward read seeks, and otherwise stores deferred skip requests for `gzread.c`/`gzwrite.c` to realize later.
- `gzoffset64()` reports the current compressed-file descriptor position, subtracting unread buffered input on the read path.
- `gzerror()` and `gzclearerr()` expose and reset error state.
- `gz_error()` centralizes message ownership: it frees prior heap messages, suppresses allocation for `Z_MEM_ERROR`, clears available buffered bytes on fatal errors, and prefixes messages with the path.

## Dependencies
- Includes `gzguts.h`.
- Uses low-level file APIs (`open`, `lseek`, `close`) through portability macros.
- Depends on `gzread.c` and `gzwrite.c` honoring deferred seek requests encoded in `state->seek`/`state->skip`.

## Integration points
- `gzopen*()` and `gzdopen()` produce the `gzFile` handles consumed by all other `gz*` APIs.
- `gzread.c` and `gzwrite.c` rely on `gz_reset()` semantics and on `gz_error()` for consistent user-visible error handling.
- `gzclose.c` depends on `state->mode` set here to dispatch close operations correctly.
- Transparent read behavior (`direct`/`how == COPY`) is coordinated with `gzread.c`.

## Risks
- Mode parsing accepts a compact string with multiple orthogonal flags; invalid combinations mostly fail by returning `NULL`, so caller diagnostics are limited at open time.
- Seeking is partially deferred. Bugs can surface only when a later read or write tries to realize `state->skip`.
- `gzoffset64()` reports compressed-file position, not uncompressed logical position; misuse by callers can produce subtle bugs.
- Error messages are dynamically allocated except for memory errors, so ownership and repeated error replacement matter.
- Large-file portability depends on the `LSEEK` macro and `_LARGEFILE64_SOURCE` setup.

## Test/build signals
- Tests should cover `gzopen`/`gzdopen` in read, write, append, and transparent/raw-adjacent configurations.
- Seek behavior needs coverage for forward seeks, backward rewinds on reads, invalid backward seeks on writes, and raw-copy-mode fast seeks.
- Error-path tests should verify that `gzerror()` includes path prefixes and that `gzclearerr()` resets read EOF state.
- Build signals depend on platform branches for wide-character open, Windows CE error reporting, and 64-bit offset APIs.
