# Research: sources/ccache/unittest/test_util_file.cpp

## Purpose
This file specifies a broad set of file I/O utilities: allocation/truncation behavior, on-disk size estimation, reading/writing/copying text and binary files, partial reads, write modes, and recursive directory traversal.

## Important APIs/data structures
- `util::fallocate`, `likely_size_on_disk`, `read_file`, `write_file`, `copy_file`, and `read_file_part`.
- `util::WriteFileMode::{unlink,in_place,exclusive}` and `util::ViaTmpFile`.
- `util::traverse_directory` and `util::DirEntry`.
- `util::Fd` plus filesystem helpers for setup.

## Control flow
The suite first checks file allocation size growth and size-on-disk rounding. It then exercises text and binary read/write/copy paths, including newline handling differences, missing-file errors, size-hint behavior, and Windows-specific UTF-16LE decoding. Separate tests cover partial reads into multiple container types, hard-link-sensitive write modes on POSIX, and traversal of nonexistent paths, files, empty directories, flat directories, and nested hierarchies.

## Dependencies
It uses `ccache/util/file.hpp`, `bytes.hpp`, `direntry.hpp`, `fd.hpp`, `filesystem.hpp`, `format.hpp`, `string.hpp`, doctest, POSIX file APIs, and `testutil.hpp`.

## Integration points
These helpers underpin nearly every on-disk operation in ccache, from cache entry reads to stats updates and directory walking. The write-mode tests are especially relevant to atomic update and hard-link semantics.

## Risks
The suite is environment-sensitive: newline behavior differs by platform, UTF-16 decoding is Windows-only, and link semantics are POSIX-only in some sections. Because it checks exact error strings and traversal order constraints, portability-layer changes can ripple here.

## Test/build signals
`util::file` is a high-value infrastructure suite. Passing it indicates that fundamental file I/O primitives still behave correctly across several edge conditions.
