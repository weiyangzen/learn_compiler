# Research: sources/cmake/Source/cmQtAutoMocUic.cxx

## Purpose
This file implements the runtime executable behind `cmake -E cmake_autogen` for `AUTOMOC` and `AUTOUIC`. It reads `AutogenInfo.json`, maintains a parse cache and settings hash, analyzes source/header contents, discovers moc/uic work, executes Qt tools in parallel, generates `mocs_compilation.cpp`, and merges depfile information for incremental rebuilds.

## Important APIs/Data Structures
- `cmQtAutoMocUicT : public cmQtAutoGenerator` is the runtime engine.
- Settings/evaluation state is split into:
  - `BaseSettingsT` and `BaseEvalT`
  - `MocSettingsT` and `MocEvalT`
  - `UicSettingsT` and `UicEvalT`
- Parse/data model:
  - `ParseCacheT` persists parsed moc/uic findings per file
  - `SourceFileT` tracks timestamps, parse data, header/source role, and build paths
  - `MappingT` ties one discovered include or source to one generated output and its includers
- Worker pipeline types:
  - parse jobs (`JobParseHeaderT`, `JobParseSourceT`)
  - cache evaluation jobs (`JobEvalCacheMocT`, `JobEvalCacheUicT`, finish fences)
  - dependency probing jobs (`JobProbeDepsMocT`, `JobProbeDepsUicT`)
  - compile jobs (`JobCompileMocT`, `JobCompileUicT`)
  - `JobMocPredefsT`, `JobMocsCompilationT`, `JobDepFilesMergeT`, `JobFinishT`
- Uses `cmWorkerPool` to parallelize work and support subprocess execution.

## Control Flow
- `InitFromInfo(...)` loads base settings, config-aware tool paths, moc/uic options, source/header inventories, and per-config behavior from JSON.
- `Process()` performs the runtime pipeline in order:
  - read settings hashes
  - read or invalidate parse cache
  - create the autogen include directory
  - enqueue jobs via `InitJobs()`
  - process the worker pool
  - write parse cache if changed
  - write new settings hashes
- Parse jobs read file contents and extract:
  - matching moc macros
  - explicit moc dependency filters
  - `#include "moc_*.cpp"` / `*.moc` forms
  - `#include "ui_*.h"` forms
- Cache evaluation jobs convert parsed text patterns into concrete mappings and discovered headers/ui files.
- Dependency probe jobs decide whether outputs must be regenerated based on settings changes, timestamps, tool timestamps, discovered dependencies, and depfile content.
- Compile jobs build and run actual `moc`/`uic` commands, optionally using response files on Windows.
- Finish jobs update `mocs_compilation.cpp`, merge depfiles, and terminate the worker pool.

## Dependencies
- Inherits common runtime behavior from `cmQtAutoGenerator`.
- Uses `cmWorkerPool` for concurrency and subprocess execution.
- Uses `cmsys::RegularExpression` for include and macro scanning.
- Uses `cmGccDepfileReader` for moc depfile ingestion.
- Uses `cmCryptoHash`, `cmFileTime`, `cmGeneratedFileStream`, and `cmSystemTools` for hashing, incremental checks, cache persistence, and filesystem work.

## Integration Points
- Consumes `AutogenInfo.json`, parse cache paths, depfile paths, settings file paths, and source inventories written by `cmQtAutoGenInitializer`.
- Produces generated moc source files, generated ui headers, `mocs_compilation.cpp`, parse cache files, settings files, and merged depfiles used by the outer build tool.
- Emits logs through the shared runtime logger and aborts the whole worker pool on fatal per-job errors.
- Honors generator-time switches such as `UseBetterGraph`, cross-config executable selection, path-prefix mode, and relaxed mode.

## Risks
- This file is the most concurrency-heavy part of the subsystem; ordering relies on fence jobs and shared mutable evaluation state.
- Regex-based source scanning is intentionally heuristic. New source patterns or malformed includes can cause missed or ambiguous mappings.
- Incremental correctness depends on several interacting caches: settings hashes, parse cache timestamps, moc depfiles, executable mtimes, and discovered input files.
- Multi-config and cross-config handling changes both executable selection and depfile/output naming, increasing regression risk.
- Pre-Qt-5.15 behavior falls back to manual dependency filters, which is less reliable than moc-native depfile support.

## Test/Build Signals
- Runtime failures surface as structured log output that includes the subprocess command and captured output.
- Settings hash changes and parse-cache refresh reasons are explicitly logged in verbose mode.
- The presence of `JobDepFilesMergeT` and `dependenciesFromDepFile(...)` shows that depfile integrity is a first-class build signal for newer Qt versions.
