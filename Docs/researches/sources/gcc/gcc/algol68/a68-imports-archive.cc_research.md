# Research: sources/gcc/gcc/algol68/a68-imports-archive.cc

## Purpose
This file locates and extracts Algol 68 export payloads from archives, including normal Unix archives, thin archives, and AIX big archives.

## Important APIs/data structures
- Archive magic helpers: `a68_is_archive_magic`.
- `Archive_file` encapsulates archive format detection, header parsing, nested archive resolution, and member-to-file mapping.
- `Archive_iterator` walks user-visible members while skipping symbol tables and other special entries.
- Public entry point `a68_find_archive_export_data(const char *filename, int fd, size_t *size)` aggregates export blobs from archive members.

## Control flow
- `Archive_file::initialize` identifies thin vs big vs normal archive format and dispatches to the appropriate initializer.
- Header readers parse either `Archive_big_header` or `Archive_header`, decode names and sizes, and handle extended-name tables, Darwin long-name entries, and nested archive offsets.
- `get_file_and_offset` maps a logical member to either an in-archive offset, an external thin-archive file, or a nested archive member.
- `a68_find_archive_export_data` iterates members, asks `a68_find_object_export_data` to read each member's export section, and concatenates all found payloads.

## Dependencies
- Depends on POSIX file APIs, `stat`, archive textual header formats, GCC helpers like `lbasename`, and Algol68 error reporting.
- Integrates directly with importer logic in `a68-imports.cc` through `a68_find_object_export_data`.

## Integration points
- Used when an Algol68 import target resolves to an archive rather than a single object or plain `.m68` export file.
- Supports thin archives and nested archives, which broadens compatibility with existing GCC/Unix archive practices.

## Risks
- Archive parsing is format-sensitive and manually implemented; malformed headers or obscure platform variants can break import resolution.
- Thin archive handling opens extra file descriptors for nested/external members and caches nested archives, so lifecycle complexity is nontrivial.
- The code concatenates all export payloads found in matching members; duplicate/conflicting module data is not resolved here.

## Test/build signals
- There are no embedded tests; meaningful validation requires sample normal, thin, and AIX big archives containing Algol68 exports.
- The comments note adaptation from the Go frontend, which is a provenance signal but not a guarantee of identical semantics.
