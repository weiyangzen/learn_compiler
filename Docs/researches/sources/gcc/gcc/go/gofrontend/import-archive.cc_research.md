# Research: sources/gcc/gcc/go/gofrontend/import-archive.cc

## Purpose

`import-archive.cc` is the archive-oriented import-data extractor for gccgo. It recognizes supported archive container formats, iterates their members, resolves thin-archive indirections and nested archive members, and returns an `Import::Stream` that concatenates Go export data found in object members. Its job is not to parse Go declarations; it locates and exposes the raw export-data payloads that `Import` can then parse.

## Important APIs and Data Structures

### Archive format constants and headers

- `armag`, `armagt`, and `armagb` identify normal, thin, and AIX big archives.
- `arfmag` is the per-member trailer marker used to validate normal archive member headers.
- `Archive_fl_header`, `Archive_header`, and `Archive_big_header` model the on-disk fixed-width text headers for AIX big and standard archive formats.

### `Import::is_archive_magic`

- `Import::is_archive_magic(const char*)` is the cheap front-door discriminator used by `import.cc` after object-file probing fails.

### `Archive_file`

- `Archive_file` encapsulates one archive descriptor plus parsed metadata: filename, fd, file size, first-member offset, extended name table, archive-kind booleans, import-site `Location`, and a cache of open nested archives.
- `initialize()` probes the file header and dispatches to `initialize_big_archive()` or `initialize_archive()`.
- `read`, `parse_decimal`, `read_header`, `read_big_archive_header`, `read_archive_header`, and `interpret_header` implement the low-level archive parsing and validation logic.
- `get_file_and_offset` resolves where a member’s actual bytes live. For normal archives this is an offset in the current file; for thin archives it may open an external file or recurse into a cached nested `Archive_file`.
- `Nested_archive_table` prevents reopening the same nested archive repeatedly.

### `Archive_iterator`

- `Archive_iterator` provides member-by-member traversal over an `Archive_file`.
- Each `Header` bundles the resolved member name, enclosing archive offset, nested archive offset, and member size.
- `read_next_header()` skips special members such as symbol tables and the extended-name table, so callers iterate only over candidate object members.

### `Stream_concatenate`

- `Stream_concatenate` subclasses `Import::Stream` and chains multiple member streams into one logical byte stream.
- `add` appends a member stream.
- `do_peek` and `do_advance` delete exhausted front streams and continue into the next one, letting `Import::import` process archives as if they were one continuous export-data source.

### `Import::find_archive_export_data`

- This is the file’s top-level API. It initializes an `Archive_file`, walks members, probes each member with `Import::find_object_export_data`, and returns either a concatenated stream, an empty string stream for empty archives, or `NULL` if no Go export data is found.

## Control Flow

1. `import.cc` identifies archive magic and calls `Import::find_archive_export_data`.
2. `Archive_file::initialize()` uses `fstat`, reads the magic bytes, marks the archive as thin or big when applicable, and initializes archive-specific offsets.
3. For normal archives, `initialize_archive()` starts after the archive magic and optionally loads the extended-name table. For AIX big archives, `initialize_big_archive()` parses the first-member offset from the fixed-length file header.
4. `Archive_iterator` walks members from `first_member_offset()` to `filesize()`, repeatedly calling `Archive_file::read_header`.
5. For each real member, `get_file_and_offset` resolves the backing file descriptor and starting offset, including recursively opening nested archives in thin archives.
6. `Import::find_object_export_data` probes the member bytes for Go export data. Successful probes are added to `Stream_concatenate`.
7. After iteration, the function returns:
   - an empty `Stream_from_string("")` for empty archives,
   - a concatenated stream if any member had export data,
   - or `NULL` if the archive had members but none contained Go export data.

## Dependencies

- Includes: `go-system.h`, `go-diagnostics.h`, and `import.h`.
- Uses POSIX file APIs and metadata (`open`, `read`, `lseek`, `fstat`, `stat`, `off_t`, `O_RDONLY`).
- Uses frontend diagnostics through `go_error_at`.
- Depends on `Import::Stream`, `Import::find_object_export_data`, `Stream_from_string`, archive-path helpers such as `IS_ABSOLUTE_PATH`, `lbasename`, and `Location` from the broader frontend environment.
- Uses standard containers `std::string`, `std::map`, and `std::list`.

## Integration Points

- `import.cc` calls `Import::is_archive_magic` and `Import::find_archive_export_data` as part of import-file discovery.
- Object-format probing is delegated back into `Import::find_object_export_data`, so this file is a container-layer adapter rather than a standalone importer.
- Thin-archive support integrates with the filesystem and with recursive `Archive_file` objects, allowing archives that reference other archives or external object files to participate in the same import pipeline.
- `Stream_concatenate` adapts archive member streams into the `Import::Stream` abstraction required by `Import::import`.

## Risks

- Archive parsing is highly format-sensitive. Fixed-width decimal fields, member-name conventions, odd-byte padding, and magic values must all match exactly; small format drift can make valid archives unreadable.
- Thin archive handling opens additional file descriptors, including nested archives. Failures or leaks in these paths could accumulate resource pressure during large imports.
- `parse_decimal` and header readers rely on textual numeric fields and manual bounds/error handling. Corrupt or adversarial archives can trigger many error paths.
- `Stream_concatenate::do_advance` assumes callers will not skip across stream boundaries in one step; that matches current import usage but is a hidden contract.
- `Archive_iterator::operator==` compares `this->off_` to `p->off` in the source. If this exact code is compiled as shown, it depends on how `p` is represented and is brittle enough to deserve scrutiny during maintenance.

## Test/Build Signals

- The file clearly needs archive-format regression coverage for normal archives, thin archives, AIX big archives, extended-name tables, nested archives, empty archives, and archives with non-Go members only.
- Error-reporting branches are rich and specific, which is a strong signal that malformed archive fixtures are expected in tests.
- The use of `Stream_from_string("")` for empty archives shows an intentional build/runtime behavior: empty archives are normal in some `gobuild` flows and should not be treated as hard failures.
- Build coupling is narrow: as long as `Import::Stream` and object-export probing stay stable, this file can evolve independently of the higher-level declaration parser.
