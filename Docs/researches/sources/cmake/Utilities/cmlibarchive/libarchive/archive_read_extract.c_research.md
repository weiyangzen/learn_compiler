# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_extract.c

## Purpose
This file provides the high-level convenience API for extracting the current entry from a read archive directly onto disk using an internally managed `archive_write_disk` object.

## Important APIs / Data Structures
- `archive_read_extract(struct archive *, struct archive_entry *, int flags)`: the only exported function in this file.
- Uses `struct archive_read_extract`, retrieved through `__archive_read_get_extract()`, to hold the lazily created `archive_write_disk` object.

## Control Flow
- `archive_read_extract()` casts the archive to `struct archive_read` and fetches the extraction helper state with `__archive_read_get_extract()`.
- If the embedded disk writer `extract->ad` does not exist yet, it allocates one with `archive_write_disk_new()` and installs standard owner-name lookup with `archive_write_disk_set_standard_lookup()`.
- It then applies caller-supplied extraction flags through `archive_write_disk_set_options()`.
- Actual work is delegated to `archive_read_extract2()`, passing the internally managed disk writer.

## Dependencies
- Depends on `archive.h`, `archive_entry.h`, `archive_private.h`, and `archive_read_private.h`.
- Relies on extraction helper allocation and cleanup implemented in `archive_read_extract2.c`.
- Uses `archive_write_disk_new()`, `archive_write_disk_set_standard_lookup()`, and `archive_write_disk_set_options()` from the write-to-disk side of libarchive.

## Integration Points
- This is a convenience wrapper above `archive_read_extract2()`, for callers that do not want to manage their own `archive_write_disk` instance.
- The extraction helper pointer is stored on the main `archive_read` object and later freed by the generic reader teardown path in `archive_read.c`.

## Risks
- Because the writer object is cached across calls, per-entry state mistakes in the write-disk backend can persist between extracted entries.
- Failure to allocate the disk writer is treated as fatal, so callers that want to recover need to use lower-level APIs.
- Owner/group lookup is set to the standard disk lookup automatically, which is convenient but may not match custom extraction policies.

## Test / Build Signals
- The file is tiny, so most validation comes from integration tests that exercise repeated extraction calls and final reader cleanup.
- Correct behavior depends on `archive_read_extract2.c` and `archive_write_disk` being linked in the build.
