# Research: sources/ccache/src/ccache/util/file.cpp
## Purpose
`file.cpp` implements the util layer’s real file-system work: copying files across platforms, reading descriptors and files, removing files safely, traversing directories in postorder, updating timestamps, and writing text or binary payloads.

## Important APIs/Data Structures
Notable helpers are `copy_file_impl`, `copy_fd`, templated `read_file` and `read_file_part`, `remove_nfs_safe`, `traverse_directory`, and `write_fd`. The implementation uses `util::Fd`, `TemporaryFile`, `DirEntry`, `PathString`, and `tl::expected` for ownership, temp staging, metadata lookup, path marshaling, and error transport.

## Control Flow
`copy_file` delegates to platform-specific `copy_file_impl`, optionally stages through a temporary file, then renames atomically. Reads loop on `read(2)` until EOF, retrying through `EINTR`. `read_file` sizes buffers from stat/Win32 APIs, grows them dynamically, and on Windows converts UTF-16LE BOM-prefixed text to UTF-8. `remove_nfs_safe` renames the target into a disposable temp name before deleting it. `traverse_directory` walks children before the parent to guarantee postorder semantics.

## Dependencies
The file depends heavily on `filesystem.hpp`, `temporaryfile.hpp`, `direntry.hpp`, `logging.hpp`, `path.hpp`, and many platform headers such as `copyfile.h`, `sendfile`, `utimensat`, and Win32 file APIs.

## Integration Points
This is a foundational dependency for cache file materialization, lock/alive file creation, logging dump output, directory cleanup, and any code that needs byte-precise reads or writes. `LongLivedLockFileManager`, `LockFile`, and `TemporaryFile` all build on this module.

## Risks
The file carries substantial platform branching. Atomicity and durability depend on mode selection and filesystem semantics, especially for NFS and symlink support. Some operations log failures and continue, so higher layers must know when a best-effort result is acceptable.

## Test/Build Signals
There are explicit template instantiations for `Bytes`, `std::string`, and `std::vector<uint8_t>`. Build behavior is gated by many feature macros such as `_WIN32`, `HAVE_COPY_FILE_RANGE`, `HAVE_DIRENT_H`, `HAVE_UTIMENSAT`, and Apple-specific `fcopyfile`.
