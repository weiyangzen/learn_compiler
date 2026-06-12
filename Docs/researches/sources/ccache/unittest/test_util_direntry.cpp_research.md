# Research: sources/ccache/unittest/test_util_direntry.cpp

## Purpose
This is the exhaustive platform-behavior suite for `util::DirEntry`, ccache’s cached file-stat abstraction. It validates existence, metadata extraction, refresh behavior, inode identity, file type classification, and multiple Windows-specific edge cases.

## Important APIs/data structures
- `util::DirEntry` constructors, `refresh`, `same_inode_as`, and metadata accessors like `device`, `inode`, `mode`, `ctime`, `mtime`, `size`, `size_on_disk`, `file_attributes`, and `reparse_tag`.
- File type predicates `exists`, `is_directory`, `is_regular_file`, and `is_symlink`.
- Local helpers `running_under_wine`, `symlinks_supported`, and several Win32 metadata adapters.

## Control flow
The suite begins with default and missing-entry behavior, then checks descriptor-based stat on POSIX, cache refresh after in-place writes, and inode equality across links. It validates regular files, directories, symlinks to files/directories/missing targets, hard links, and special files like tty, null, FIFO, and Windows block devices. Under `_WIN32`, it adds readonly-file permissions, executable-file mode mapping, pending-delete handling, stat under no-sharing handles, and a well-known directory junction case. Several cases are conditionally skipped under Wine or when symlink privileges are unavailable.

## Dependencies
It depends on `ccache/util/direntry.hpp`, `defer.hpp`, environment/file/filesystem/fd utilities, `wincompat.hpp`, doctest, POSIX or Win32 APIs, and `testutil.hpp`.

## Integration points
`DirEntry` is a core filesystem primitive used by cache eviction, file hashing, lock handling, and traversal code. This test file shows it normalizes radically different POSIX and Win32 metadata models into one interface.

## Risks
The suite is environment-sensitive and platform-conditional. It relies on specific Windows kernel behaviors, symlink availability, device presence, and struct-stat field availability. Because it checks many low-level metadata fields exactly, any portability-layer refactor can break it.

## Test/build signals
`util::DirEntry` is one of the strongest filesystem regression suites in the subset. Passing it gives confidence that ccache’s stat abstraction still matches real OS behavior closely enough for cache correctness.
