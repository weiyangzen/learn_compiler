# Research: sources/cmake/Source/CTest/cmParsePHPCoverage.cxx

## Purpose
Implements import of xdebug-style PHP coverage dumps stored as serialized PHP arrays.

## Important APIs/Data Structures
- `ReadPHPCoverageDirectory` scans a directory of dumped coverage files and feeds each into `ReadPHPData`.
- `ReadPHPData`, `ReadArraySize`, `ReadFileInformation`, `ReadCoverageArray`, `ReadInt`, and `ReadUntil` together implement a small parser for the serialized array format.
- Coverage data is accumulated directly into `Coverage.TotalCoverage[fileName]` as per-line hit vectors.

## Control Flow
- The directory loader skips `.` and `..`, then parses each file as a serialized PHP array-of-arrays structure.
- Per-file entries yield a source path plus a sparse line->hit map; the parser expands vectors as needed, normalizes negative xdebug values, and merges repeated observations by addition.

## Dependencies
- Depends on directory/file-stream helpers, `cmCTest`, `cmCTestCoverageHandlerContainer`, and CMake string/system utilities.

## Integration Points
- Used when PHP test environments dump xdebug coverage in the serialized format described in the file comments, rather than a richer XML/JSON report.

## Risks
- The parser is intentionally hand-rolled and format-specific, so any change in xdebug dump shape can break ingestion.
- Coverage semantics for negative values are normalized heuristically; if upstream meaning changes, imported coverage may be misleading.

## Test/Build Signals
- Signals include explicit CTest error logs for malformed serialized data and successful population of per-file line-hit vectors for PHP sources.
