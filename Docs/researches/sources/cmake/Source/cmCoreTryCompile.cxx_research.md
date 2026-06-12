# Research: sources/cmake/Source/cmCoreTryCompile.cxx

## Purpose
Implements the shared `try_compile` and `try_run` build pipeline. It parses multiple command signatures, synthesizes or reuses a probe project, invokes the nested CMake build, and records the result for callers and configure logs.

## Important APIs/Data Structures
`cmCoreTryCompile::Arguments` carries parsed keywords such as sources, generated source content, link settings, copy-file directives, and run-only outputs. Core entry points are `ParseArgs`, `TryCompileCode`, `CleanupFiles`, `FindOutputFile`, `WriteSource`, and `WriteTryCompileEventFields`; parser tables are built with `cmArgumentParser` helpers.

## Control Flow
`ParseArgs` distinguishes the old positional signature from the newer `PROJECT` and `SOURCE*` forms, normalizes empty optional values, and preserves source-type context. `TryCompileCode` validates signature-specific rules, creates or chooses a binary directory, materializes any `SOURCE_FROM_*` inputs, detects enabled languages, writes a scratch `CMakeLists.txt`, forwards selected policies and cache variables, calls `cmMakefile::TryCompile`, records the result variable, optionally discovers and copies the built artifact, and returns a `cmTryCompileResult` snapshot.

## Dependencies
Depends heavily on `cmMakefile`, `cmGlobalGenerator`, `cmState`, `cmTarget`, `cmSystemTools`, `cmExportTryCompileFileGenerator`, `cmScriptGenerator`, `cmConfigureLog`, and policy/experimental feature metadata. It also uses `cmsys` filesystem and regex utilities for scratch project creation and cleanup.

## Integration Points
This file is the execution engine behind the public `try_compile` and `try_run` commands. It integrates with outer-project policy state, language enablement, toolchain and platform propagation, imported target export generation, configure logging, and special artifact handling such as Emscripten `.wasm` output discovery.

## Risks
Behavior is sensitive to policy state and signature selection, so regressions can silently change probe semantics across CMake versions. The scratch-directory cleanup path is safety-guarded by `IsTemporary`, but mistakes in temporary-path classification or output-location recording would either leak files or prevent `COPY_FILE` from succeeding.

## Test/Build Signals
The file contains many explicit fatal-error paths, multi-config handling branches, and policy-conditioned warnings that act as observable behavior signals during CMake tests. There are no unit tests in this file, so confidence comes from higher-level `try_compile`/toolchain test coverage and from compile-time constants such as the supported language and feature-forwarding tables.
