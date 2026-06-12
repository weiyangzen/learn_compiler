# Research: sources/automake/lib/Automake/XFile.pm

## Purpose
Wraps `IO::File` with fatal-on-error semantics, file-name tracking, CRLF normalization, and cautious locking behavior so Automake file I/O fails loudly instead of silently.

## Important APIs/Data Structures
Inherits from `IO::File` and exports its symbols. Important methods are `new`, `open`, `close`, `getline`, `getlines`, `name`, `lock`, `seek`, and `truncate`. The opened filename is stored in the handle’s hash slot under `autom4te_xfile_file`.

## Control Flow
`new` allocates a handle and optionally opens immediately. `open` records the name, delegates to `IO::File::open`, fails via `fatal` on error, and forces binary mode for write-like opens to avoid CRLF output on Windows. `getline` normalizes `\r\n` to `\n`, including in slurp mode. `lock` tolerates unsupported locking on some filesystems unless `MAKEFLAGS` indicates a parallel make, in which case it escalates locking failures.

## Dependencies
Uses `IO::File`, `Errno`, optional `Fcntl` constants, `Automake::FileUtils::handle_exec_errors`, and channel modules for diagnostics.

## Integration Points
`Automake::FileUtils::contents` uses `Automake::XFile` for safe reads. Any Automake generator writing files or lock-protected temporaries can rely on this class for consistent error handling. It is packaged through `sources/automake/lib/Automake/local.mk`.

## Risks
The typeglob-hash hack for storing file names depends on Perl handle internals. Locking intentionally ignores some filesystem errors in non-parallel mode, so serialization guarantees are weaker outside parallel builds. `close` may convert a subprocess-style status error into a file-close failure path through `handle_exec_errors`, which can be surprising if the handle is actually a pipe.

## Test/Build Signals
The module contains explicit platform accommodations for Windows line endings and NFS locking quirks, which are strong portability signals. Its POD documents undef-triggered close checking and lock semantics. Distribution is declared in `dist_perllib_DATA`.
