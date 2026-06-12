# Research: sources/gcc/gcc/rust/metadata/rust-imports.h

## Purpose
`rust-imports.h` defines the Rust frontend's import-data reading abstraction. It provides the `Import` class, nested stream interface, and concrete stream adapters used to locate package export data and read serialized metadata or proc-macro information from strings, buffers, and files.

## Important APIs/Data Structures
- `add_search_path(const std::string &path)` exposes a global hook for extending package lookup paths.
- `Import::Stream` is the core read interface. It tracks byte position and an error flag, and exposes `peek_char`, `peek`, `get_char`, `at_eof`, `match_*`, `require_*`, `advance`, `pos`, plus virtual `do_peek` and `do_advance`.
- `Import::open_package` returns `std::pair<std::unique_ptr<Stream>, std::vector<ProcMacro::Procmacro>>`, coupling metadata bytes with proc-macro descriptors discovered during package opening.
- Static helpers on `Import` include `try_package_in_directory`, `try_suffixes`, `find_export_data`, `find_object_export_data`, `is_archive_magic`, and `find_archive_export_data`, which indicate support for both plain object files and archives.
- Concrete stream implementations are `Stream_from_string`, `Stream_from_buffer`, and `Stream_from_file`. They each implement the `Import::Stream` virtual interface with different storage backends.

## Control Flow
- Callers typically start at `Import::open_package`, which is declared as the public package-resolution entry point and internally fans out to directory and file-format helpers.
- Reads flow through `Import::Stream`: `get_char` delegates to `peek_char` and then advances; `peek_char` depends on `do_peek`; `require_*` methods validate upcoming bytes and advance even on mismatch.
- `Import` wraps a stream and re-exposes a narrower metadata-reader API (`read`, `match_c_string`, `require_c_string`, `advance`, `pos`) tied to the import statement `location_t`.
- The concrete stream classes keep position locally and only implement the backend-specific `do_peek`/`do_advance` logic; higher-level matching and error tracking stay centralized in `Import::Stream`.

## Dependencies
- Includes `rust-system.h`, `rust-location.h`, and `rust-proc-macro.h`.
- Uses `std::string`, `std::unique_ptr`, `std::pair`, and `std::vector`.
- File-backed reading depends on POSIX-style file descriptors (`int fd`, `off_t`) and buffer ownership via `malloc`/`free`.

## Integration Points
- This header sits between filesystem/package discovery and whatever metadata deserializer consumes export data bytes.
- The proc-macro vector returned by package-opening functions connects package import with Rust proc-macro loading.
- `location_t` threads source locations into stream validation so downstream import parsing can issue diagnostics against the originating import statement.

## Risks
- `Import::Stream` keeps separate position state from concrete adapters, so implementations must keep `do_advance` behavior consistent with the base class's `pos_` tracking.
- `clear_stream()` sets the internal unique pointer to `NULL`; any later accidental use would be a logic error.
- Several critical routines are only declared here, so callers depend on hidden implementation details for suffix probing, archive recognition, and export-data extraction.
- `Stream_from_buffer` assumes malloc-owned input and always frees it in the destructor, which is unsafe if ownership conventions drift.

## Test/Build Signals
- No selftests appear in this header.
- Build success depends on matching definitions for every declared `Import` and `Stream_from_file` method elsewhere.
- Useful regression signals would cover package search-path resolution, archive/object export-data discovery, proc-macro extraction, and stream matching/error-position behavior.
