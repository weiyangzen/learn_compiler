# Research: sources/cmake/Source/CTest/cmCTestUploadCommand.cxx

## Purpose
Implements the `ctest_upload` command that packages arbitrary files into an `Upload.xml` submission payload for CDash-style dashboards.

## Important APIs/Data Structures
- `ExecuteUpload` sorts and de-duplicates the requested file list, validates file existence, base64-encodes each file, and writes the `Upload.xml` document.
- `InitialPass` binds `FILES` and `QUIET` arguments through the generic command argument parser.

## Control Flow
- The command normalizes the input file list first so repeated file arguments do not produce duplicate XML entries.
- Missing files are rejected via fatal makefile messages and removed from the list before XML emission continues.
- Successful execution opens `Upload.xml`, writes site/build metadata, emits one `<File>` entry per payload, and inserts base64 content under `<Content encoding="base64">`.

## Dependencies
- Depends on `cmCTest`, `cmMakefile`, `cmGeneratedFileStream`, `cmXMLWriter`, `cmSystemTools`, the generic argument parser, and base64 support on the CTest object.

## Integration Points
- Used by dashboard scripts that need to attach auxiliary artifacts beyond the standard test/build/update parts.
- The generated XML becomes a submission file just like other CTest dashboard parts.

## Risks
- Non-existent files are treated as fatal configuration errors, so callers need to pre-filter paths when upload inputs are optional.
- Large artifacts can inflate XML size significantly because content is embedded inline as base64.

## Test/Build Signals
- Strong signals are the existence and contents of `Upload.xml`, explicit fatal messages for missing files, and optional quiet-mode suppression of per-file logging.
