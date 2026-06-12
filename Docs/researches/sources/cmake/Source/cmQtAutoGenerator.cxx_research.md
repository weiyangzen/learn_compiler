# Research: sources/cmake/Source/cmQtAutoGenerator.cxx

## Purpose
This file implements the common runtime base used by `cmake_autogen` and `cmake_autorcc`. It provides logging, portable file I/O, JSON info-file parsing, project-directory normalization, and the common `Run(...)` template method that loads metadata and dispatches to subclass-specific processing.

## Important APIs/Data Structures
- `cmQtAutoGenerator::Logger` manages verbosity, color toggles, thread-safe stdout/stderr emission, and structured subprocess error reporting.
- Static filesystem helpers:
  - `MakeParentDirectory(...)`
  - `FileRead(...)`
  - `FileWrite(...)`
  - `FileDiffers(...)`
- `InfoT` is the JSON reader/validator with typed accessors for strings, bools, unsigned ints, arrays, and config-specific keys.
- `SettingsFind(...)` extracts line-based `key:value` hashes from settings files used for incremental rebuild decisions.
- `MessagePath(...)` rewrites absolute paths into `SRC:` or `BIN:` forms for cleaner diagnostics.
- `Run(...)` is the key orchestration method shared by all runtime generators.

## Control Flow
- `Logger` initializes itself from environment variables `VERBOSE` and `COLOR`.
- `Run(...)` records the selected info file and configuration, loads the info file timestamp, parses JSON through `InfoT`, reads common project-directory fields and verbosity, invokes virtual `InitFromInfo(...)`, then invokes virtual `Process()`.
- `InfoT` accessors first validate JSON type/shape and emit structured errors through the base logger on mismatch.
- File helpers avoid partial failures by returning explicit error strings instead of logging directly.

## Dependencies
- Uses `cm3p/json` for parsing.
- Uses `cmsys::ifstream`/`ofstream` plus `cmSystemTools` for filesystem and environment access.
- Depends on `cmQtAutoGen` helpers for generator names, quoting, and shared enums.
- The implementation is intentionally independent of moc/uic/rcc specifics; derived classes supply those.

## Integration Points
- `cmQtAutoMocUicT` and `cmQtAutoRccT` both inherit this class and rely on `Run(...)` as their external entry path.
- The JSON schema consumed here is written by `cmQtAutoGenInitializer`.
- Logging methods are designed for concurrent worker usage, which matters for `cmQtAutoMocUicT`.

## Risks
- Runtime correctness depends on the info-file schema remaining synchronized with generator-time writers; `InfoT` will fail hard on mismatches.
- `SettingsFind(...)` uses simple line scanning, so settings-file format changes are tightly constrained.
- Logger output order is protected by a mutex, but message content and verbosity decisions remain distributed across subclasses.

## Test/Build Signals
- Failure to load the info file timestamp or parse JSON immediately aborts the runtime tool, making malformed metadata easy to detect.
- Type-specific `InfoT` validation provides strong negative signals for schema drift.
- Environment-controlled verbosity and color behavior are explicit runtime knobs that can be exercised in build tests.
