# Research: sources/gcc/gcc/rust/metadata/rust-imports.cc

## Purpose
This file implements top-level Rust import discovery and stream access. It manages the search path list, resolves crate filenames through direct lookup and suffix heuristics, probes files for embedded export data, and provides the core `Import::Stream` abstractions used by metadata readers.

## Important APIs/data structures
- Global `search_path` stores directories added by `add_search_path(const std::string&)`.
- `Import::open_package(...)` is the main entry point for locating an importable crate and any associated proc macros.
- `Import::try_package_in_directory(...)`, `try_suffixes(...)`, `find_export_data(...)`, and `find_object_export_data(...)` implement the search/probe pipeline.
- `Import` objects pair a `std::unique_ptr<Stream>` with a source `location_t`.
- `Import::Stream` defines buffered peek/advance semantics plus helpers like `peek_char()`, `match_bytes()`, and `require_bytes()`.
- `Stream_from_file` is the file-backed `Import::Stream` implementation shown in this file.

## Control flow
- `open_package()` first classifies the requested filename as local or search-path based, folds in `relative_import_path` for relative imports, then tries each search path entry and finally the raw filename.
- `try_package_in_directory()` attempts to open the given path directly, falls back through suffix transformations (`.rox`, `libNAME.so`, `libNAME.a`, `.o`), loads proc macros, and then asks `find_export_data()` whether Rust export data exists.
- `find_export_data()` first tries object-file extraction via `rust_read_export_data`; if that fails, it checks for raw metadata files beginning with `kMagicHeader`, and then for archive files via `is_archive_magic()`.
- `Import::read()` and `Import::Stream::require_bytes()` centralize stream diagnostics and position tracking.
- `Stream_from_file::do_peek()` reads ahead without consuming by combining a local cache with `lseek` rewind, while `do_advance()` advances both file position and cache state.

## Dependencies
- Includes diagnostics, import declarations, object export hooks, and metadata framing constants.
- Uses POSIX file APIs (`open`, `read`, `lseek`, `close`, `fstat`) and GCC path helpers/macros such as `IS_ABSOLUTE_PATH` and `lbasename`.
- Integrates with macro loading through `load_macros(found_filename)`, declared elsewhere in the import subsystem.

## Integration points
- Language-option handling populates `search_path` through `add_search_path()`.
- Metadata readers such as `ExternCrate` consume the `Import::Stream` instances produced here.
- Archive handling is delegated to `rust-import-archive.cc`, and object-file section extraction to `rust-object-export`.
- Driver flags forwarded in `lang-specs.h` (`-I`, `-L`) ultimately influence import discovery through this subsystem.

## Risks
- Search behavior is subtle: direct-path, relative-import, and search-path logic must stay aligned with user expectations and with GCC driver option forwarding.
- `find_export_data()` stops on the first existing file even if it lacks Rust export data, matching the documented policy but potentially surprising users with shadowing issues in search paths.
- `Stream_from_file` relies heavily on `lseek`-based peeking; non-seekable descriptors would not fit this model.

## Test/build signals
- No local selftests are visible in this file.
- Runtime signals include successful crate resolution with `.rox`, `.so`, `.a`, and `.o` suffixes, correct diagnostics when files exist but contain no Rust export data, and stable import stream behavior under metadata parsing.
