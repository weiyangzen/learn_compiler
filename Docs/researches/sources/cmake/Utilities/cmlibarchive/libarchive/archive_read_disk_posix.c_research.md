# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_disk_posix.c

## Purpose
This file implements the POSIX `archive_read_disk` backend: a filesystem tree walker plus an `archive`-style read interface that exposes live disk entries as `archive_entry` headers and file content blocks.

## Important APIs / Data Structures
- `archive_read_disk_new()`: allocates `struct archive_read_disk`, installs the disk-reader vtable, creates the reusable `archive_entry`, and seeds default lookup and behavior hooks.
- `archive_read_disk_open()` / `_archive_read_disk_open()`: start traversal from a pathname.
- `_archive_read_next_header()` / `_archive_read_next_header2()`: expose the next filesystem object as an archive header.
- `_archive_read_data_block()`: streams regular-file contents, honoring sparse maps.
- Configuration APIs include `archive_read_disk_set_symlink_logical()`, `_physical()`, `_hybrid()`, `archive_read_disk_set_behavior()`, `archive_read_disk_set_matching()`, `archive_read_disk_set_metadata_filter_callback()`, and owner lookup setters.
- Central structures are `struct archive_read_disk`, `struct tree`, `struct tree_entry`, and `struct filesystem`.

## Control Flow
- Initialization in `archive_read_disk_new()` wires the disk-specific vtable and default hooks for trivial owner lookups and tree-relative opening.
- `_archive_read_disk_open()` constructs a `tree` rooted at the requested pathname and moves the archive into header-reading state.
- Header iteration flows through `_archive_read_next_header2()`, which clears any prior open entry fd, resets the reusable entry, and loops on `next_entry()` until it gets a non-`ARCHIVE_RETRY` result.
- `next_entry()` drives the internal `tree_next()` state machine. It handles fatal traversal errors, regular visits, and the directory post-descent/post-ascent notifications used by the walker.
- For each candidate entry, `next_entry()`:
  - gathers `lstat`/`stat` data depending on symlink mode,
  - applies path/time/owner matching filters,
  - enforces mount-traversal and nodump behavior,
  - copies basic stat data into the entry,
  - resolves uname/gname,
  - invokes the metadata filter callback if present,
  - calls `archive_read_disk_entry_from_file()` for deeper metadata.
- Successful regular-file headers transition to `ARCHIVE_STATE_DATA`, initialize `entry_remaining_bytes`, and run `setup_sparse()` so data reads can emit logical extents only.
- `_archive_read_data_block()` lazily opens the current file, allocates a suitably aligned buffer based on the current filesystem’s transfer properties, skips sparse holes by advancing offsets, reads bytes into the buffer, and closes/restores timestamps when EOF is reached.
- `archive_read_disk_descend()` and `archive_read_disk_can_descend()` let callers control whether the tree walker enters a directory returned by the current header.

## Dependencies
- Depends on extensive POSIX APIs: `opendir/readdir`, `open/openat`-style relative access, `fchdir`, `stat/lstat`, `ioctl`, `utimes`, and filesystem-specific alignment or sparse capabilities.
- Uses `archive_string`, `archive_entry`, and private archive internals.
- Calls into `archive_read_disk_entry_from_file.c` for metadata enrichment and uses `archive_read_disk_private.h` for shared structure definitions.

## Integration Points
- This is the main POSIX implementation behind the public `archive_read_disk_*` API declared in `archive.h`.
- `archive_read_disk_set_standard_lookup.c` can replace the default trivial owner lookup callbacks used here.
- Matching and exclusion callbacks integrate with `archive_match_*` APIs passed in from higher-level callers.
- Extraction or packaging tools can treat the live filesystem as an input archive by using this reader exactly like other `archive_read` handles.

## Risks
- The tree walker is large and stateful, with manual current-directory management; mistakes can strand the process in the wrong directory or leak descriptors.
- Symlink mode handling is subtle because traversal and metadata semantics differ between `L`, `P`, and `H`.
- Buffer alignment and sparse-read handling are filesystem-aware optimizations; regressions can silently fall back to slower I/O or mis-handle sparse offsets.
- The reader mixes warnings, retries, and fatal errors during traversal, so callers that ignore non-fatal statuses may miss metadata loss or skipped files.
- There are unavoidable TOCTOU windows between directory enumeration, stat calls, and file opens.

## Test / Build Signals
- The file requires POSIX directory traversal support and explicitly errors out at compile time without `fchdir`.
- There are many feature-conditioned paths for nodump flags, restore-atime, filesystem transfer alignment, and sparse handling; platform-matrix testing matters.
- Strong regression signals include symlink traversal modes, mount-boundary traversal, delayed file disappearance, sparse regular-file reads, and explicit caller-controlled directory descent.
