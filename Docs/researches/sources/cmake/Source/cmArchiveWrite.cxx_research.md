# Research: sources/cmake/Source/cmArchiveWrite.cxx

## Purpose
Implements a libarchive-backed archive writer used by CMake commands that need deterministic archive creation. It owns archive and disk handles, configures compression/format behavior, and streams data into a caller-supplied `std::ostream`.

## Important APIs/Data Structures
- Exposes or references `cmArchiveWrite::Entry`.
- Exposes or references `cmArchiveWrite::Callback`.
- Exposes or references `cmArchiveWrite::cmArchiveWrite`.
- Exposes or references `cmSystemTools::GetEnv`.
- Exposes or references `cmArchiveWrite::Open`.
- Exposes or references `cmArchiveWrite::~cmArchiveWrite`.

## Control Flow
Construction performs most of the heavy setup: choose the archive format, select compression filters, configure threading/compression-level options, and apply encoding rules with platform-specific pathname handling. The public pipeline is `Open()` followed by `Add()`, which branches into `AddPath()`, `AddFile()`, and `AddData()` for recursive directory traversal and file streaming; errors are captured as strings instead of thrown.

## Dependencies
- Includes `cmArchiveWrite.h`.
- Includes `cstdlib`.
- Includes `ctime`.
- Includes `iostream`.
- Includes `limits`.
- Includes `sstream`.
- Includes `string`.
- Includes `thread`.

## Integration Points
Integrated with archive-producing commands and utilities that need deterministic streaming archive creation. The class sits between CMake command code and libarchive/cmsys filesystem helpers. The listed companion file `sources/cmake/Source/cmArchiveWrite.h` is the closest local implementation/declaration partner.

## Risks
Archive correctness depends on external libarchive behavior, platform encoding differences, file metadata handling, and reproducibility knobs such as timestamps and permissions. Compression-option mismatches or path-encoding mistakes can yield corrupt archives or non-reproducible outputs.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmArchiveWrite.cxx` with about 596 source lines. Contains Windows-specific compilation branches. Depends on libarchive headers such as `archive.h`/`archive_entry.h`.
