# Research: sources/ccache/src/ccache/core/resultextractor.cpp
## Purpose
Implements a result-entry visitor that materializes every stored output into an arbitrary directory for debugging or manual inspection.

## Important APIs/Data Structures
- `ResultExtractor::on_embedded_file` writes extracted bytes to `ccache-result<suffix>`.
- `ResultExtractor::on_raw_file` resolves the sidecar path through the injected callback, validates its size, reads it, and delegates to `on_embedded_file`.

## Control Flow
- Embedded entries derive their output suffix from `result::file_type_to_string`; pseudo names like `<stdout>` are normalized into file extensions.
- Raw entries are only supported when the caller provided a `GetRawFilePathFunction`, which is how local-storage inspection passes raw-object locations.

## Dependencies
- Uses result metadata, `DirEntry`, file read/write helpers, and filesystem utilities.

## Integration Points
- Wired to the `--extract-result` CLI path in `mainoptions.cpp`.
- Supports local-storage result entries by cooperating with `LocalStorage::get_raw_file_path`.

## Risks
- Non-local results cannot satisfy raw-file extraction and trigger an error.
- The extractor trusts file-type-to-string naming and writes into the current directory, so callers need to control the destination directory carefully.

## Test/Build Signals
- Explicit size validation and exception wrapping indicate corruption handling is part of the intended behavior.
