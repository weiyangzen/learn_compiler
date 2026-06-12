# Research: sources/cmake/Source/cmDependsC.cxx

## Purpose
Implements C/C++ include scanning for Makefile generators. It recursively walks source and header files, applies optional include-line transforms, caches discovered includes, and emits makefile/internal dependency files.

## Important APIs/Data Structures
- Constructor configures include paths, scan/complain regexes, transforms, and cache file paths.
- `WriteDependencies`, `Scan`, `ReadCacheFile`, `WriteCacheFile`, `SetupTransforms`, `ParseTransform`, and `TransformLine`.
- `FileCache`, `HeaderLocationCache`, `Encountered`, and `Unscanned` hold traversal state.
- Regex markers persist scanner configuration into the include-cache file.

## Control Flow
`WriteDependencies` seeds the queue with source files, reuses `ValidDeps` when available, and otherwise performs a breadth-first scan of reachable headers. Each file is resolved via absolute path, quoted-include directory, or include search path; cached scan results are reused when possible. `Scan` reads lines, optionally rewrites macro-based includes into plain include syntax, matches `#include`/`#import`, and enqueues recursively scanned headers.

## Dependencies
Uses `cmsys::RegularExpression`, file streams, `cmLocalUnixMakefileGenerator3`, `cmGlobalUnixMakefileGenerator3`, `cmMakefile`, `cmSystemTools`, and `cmList`.

## Integration Points
This class specializes `cmDepends` for C-family languages. It consumes `CMAKE_<LANG>_INCLUDE_REGEX_*` and `CMAKE_INCLUDE_TRANSFORMS`, writes `<lang>.includecache`, and emits dependency rules shaped by generator line-continuation behavior.

## Risks
The scanner is intentionally preprocessor-lite and documents correctness gaps for duplicated header names and quote-vs-angle resolution. Cache validity depends on file timestamps plus serialized regex/transform configuration, so mismatches outside those inputs could leave stale results.

## Test/Build Signals
The file has many observable branches: missing headers, transform parsing, cache reuse, BOM handling, and long-line dependency output. Comments reference known correctness limits and an issue number, which is a strong regression-test signal.
