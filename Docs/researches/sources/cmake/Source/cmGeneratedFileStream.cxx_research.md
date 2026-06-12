# Research: sources/cmake/Source/cmGeneratedFileStream.cxx

## Purpose
Implements atomic generated-file output for CMake, including temporary-file staging, copy-if-different replacement, optional gzip compression, and optional alternate text encodings.

## Important APIs/Data Structures
- `cmGeneratedFileStream` wraps `cmsys::ofstream` plus the private `cmGeneratedFileStreamBase`.
- High-level methods: constructors, `Open`, `Close`, `SetCopyIfDifferent`, `SetCompression`, `SetCompressionExtraExtension`, `SetName`, `SetTempExt`, and `WriteAltEncoding`.
- Base-class helpers: `Open`, `Close`, `RenameFile`, and `CompressFile`.
- State includes `Name`, `TempName`, `TempExt`, `CopyIfDifferent`, `Okay`, `Compress`, and `CompressExtraExtension`.

## Control Flow
- Base `Open` collapses the final destination path, synthesizes a temporary filename, deletes any stale temp file, and ensures the parent directory exists.
- Stream construction/open then opens the temp file, optionally imbues an alternate codecvt, and writes a UTF-8 BOM when requested.
- `cmGeneratedFileStream` destructor records whether stream writes stayed valid; the base destructor then calls `Close`, which decides whether to replace the destination.
- Replacement occurs only when a destination exists, writes succeeded, and either `CopyIfDifferent` is off or file contents differ.
- If compression is enabled, the temp file is gzip-compressed to an intermediate `.temp.gz` file before rename; otherwise the temp file is renamed directly.
- Regardless of replacement, the temp file is removed at the end.

## Dependencies
- Uses `cmSystemTools` for path, directory, diff, rename, random-name, and error utilities.
- Uses `cmsys::ofstream`, locale/codecvt support, and optional zlib compression when not bootstrapping.
- Compile-time behavior changes under `CMAKE_BOOTSTRAP`.

## Integration Points
- Used anywhere CMake writes generated artifacts that should appear atomically and avoid needless timestamp churn.
- Compression support suggests integration with generators or packaging code that emits `.gz` outputs.
- Alternate encoding support is relevant for generated files requiring BOMs or non-default text encoding.

## Risks
- Destructor-driven replacement means callers who forget `Close()` still rely on implicit cleanup; partial stream failures must be captured correctly in `Okay`.
- Compression and rename behavior are platform/filesystem sensitive; failures can leave outputs unchanged with only temp cleanup as evidence.
- `CopyIfDifferent` depends on bytewise comparison, so encoding/BOM changes can force rewrites even if logical content is equivalent.

## Test/Build Signals
- Good tests cover atomic replace, unchanged-file preservation with `CopyIfDifferent`, compression on/off, custom temp extensions, BOM emission, and bootstrap builds without codecvt/zlib.
- Compile-time signals include `CMAKE_BOOTSTRAP` and zlib availability.
