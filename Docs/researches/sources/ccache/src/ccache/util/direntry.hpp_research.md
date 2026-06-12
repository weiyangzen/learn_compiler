# Research: sources/ccache/src/ccache/util/direntry.hpp

## Purpose
Declares a cached directory-entry/stat wrapper that offers more control and metadata than `std::filesystem::directory_entry`.

## Important APIs/data structures
The main type is `util::DirEntry`, with platform-specific `stat_t`, lazy constructors from path or file descriptor, accessors like `exists`, `path`, `same_inode_as`, `device`, `inode`, `mode`, `atime`, `ctime`, `mtime`, `size`, `size_on_disk`, `is_directory`, `is_regular_file`, `is_symlink`, and `refresh`.

## Control flow
The interface is built around lazy metadata fetching through the private `do_stat()` function. Query methods trigger the cached stat load on demand, while `refresh()` invalidates and reloads it.

## Dependencies
Depends on time utilities, `wincompat`, system `stat` structures, and filesystem paths.

## Integration points
This type is a core filesystem abstraction used by storage, cleanup, and temp-file code. The distinction between `operator bool()` and `exists()` is especially important for symlink-aware callers.

## Risks
The lazy cached model improves performance but can surprise callers if files change after construction and `refresh()` is not used. Platform-specific metadata fields also make some behavior conditional on OS.

## Test/build signals
Detailed comments document behavioral differences from `std::filesystem`, which is a strong signal that callers rely on those differences intentionally.
