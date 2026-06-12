# Research: sources/cmake/Source/CTest/cmCTestCoverageHandler.cxx

## Purpose
Implements the main CTest coverage pass. `ProcessHandler()` clears prior coverage submissions, discovers available coverage formats, aggregates per-line and per-branch counts into shared maps, and emits both `Coverage.xml` summary output and chunked `CoverageLog-N.xml` detail files.

## Important APIs/Data Structures
`cmCTestCoverageHandlerContainer` carries shared state across format-specific parsers: source/build roots, aggregate coverage maps, error count, log stream, and quiet flag. Key methods are `ProcessHandler()`, `ShouldIDoCoverage()`, `PopulateCustomVectors()`, the format readers such as `HandleGCovCoverage()`, `HandleLCovCoverage()`, `HandleClangSourceCodeCoverage()`, `HandleTracePyCoverage()`, and label helpers such as `LoadLabels()` and `WriteXMLLabels()`.

## Control Flow
`ProcessHandler()` checks time budget and build/source directory configuration, loads label metadata, prepares logging, populates exclusion regexes, then tries Bullseye first as a full alternate path. If Bullseye is not active, it sequentially runs GCov, Intel/codecov LCOV, clang source coverage, Trace.py, PHP/Xdebug, Cobertura, Mumps/Cache, Jacoco, BlanketJS, and Delphi handlers, all of which mutate `cont.TotalCoverage` and optional branch maps. It then computes uncovered files from extra globs, iterates every covered file to reopen source text and serialize line-by-line XML, rolls log files every 100 sources, and finally writes aggregate LOC and percentage totals.

## Dependencies
This file depends on `cmCTest` for configuration, logging, XML lifecycle, command execution, and short-path conversion. It also relies on multiple parser classes (`cmParsePHPCoverage`, `cmParseCoberturaCoverage`, `cmParseGTMCoverage`, `cmParseJacocoCoverage`, `cmParseBlanketJSCoverage`, `cmParseDelphiCoverage`, `cmParseCacheCoverage`), filesystem/process helpers from `cmSystemTools`, `cmsys::Glob`, `cmUVProcessChain`, and XML/file writers.

## Integration Points
The handler is fed by `CTEST_CUSTOM_COVERAGE_EXCLUDE`, `CTEST_EXTRA_COVERAGE_GLOB`, `CoverageCommand`, `CoverageExtraFlags`, and several environment variables such as `COBERTURADIR` and `COVFILE`. It integrates with generated metadata under `CMakeFiles/TargetDirectories.txt` and per-target `Labels.txt`, and it submits output through the generic handler/XML pipeline used by CTest dashboard parts.

## Risks
The implementation is large and stateful, so parser-specific failures can silently skew totals even when execution continues. Source-file matching is heuristic in several backends, especially GCov, Trace.py, Intel LCOV, and Bullseye, which creates risk around generated sources, renamed files, or out-of-tree layouts. Label filtering and `.NoDartCoverage` checks can also hide files unexpectedly if path normalization differs between source and build trees.

## Test/Build Signals
Behavior is exercised only when the CTest coverage part runs with actual coverage artifacts present. The code contains explicit log markers for missing tools, malformed parser output, unreadable source files, and summary totals, so runtime logs and produced `Coverage*.xml` files are the primary validation signals rather than compile-time checks.
