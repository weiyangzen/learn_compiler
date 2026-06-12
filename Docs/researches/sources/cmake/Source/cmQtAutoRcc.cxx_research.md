# Research: sources/cmake/Source/cmQtAutoRcc.cxx

## Purpose
This file implements the runtime executable behind `cmake -E cmake_autorcc`. It reads one qrc-specific info file, decides whether the qrc output must be rebuilt, runs `rcc` when needed, writes/compares a settings hash, and in multi-config mode maintains a stable wrapper source file that includes the config-specific output.

## Important APIs/Data Structures
- `cmQtAutoRccT : public cmQtAutoGenerator` is the runtime engine.
- Core methods:
  - `InitFromInfo(...)`
  - `Process()`
  - `SettingsFileRead()`
  - `SettingsFileWrite()`
  - `TestQrcRccFiles(...)`
  - `TestResources(...)`
  - `TestInfoFile()`
  - `GenerateRcc()`
  - `GenerateWrapper()`
- Key state includes qrc paths, output names, lock file, settings hash, `RccListOptions_`, resolved input resource list, and timestamps for qrc, output, and executable files.

## Control Flow
- `InitFromInfo(...)` loads config-sensitive paths, executable selection, list options, output naming, and input resources from the JSON metadata.
- `Process()` performs a compact incremental pipeline:
  - read and possibly invalidate the settings file under a file lock
  - decide whether regeneration is required based on qrc existence, output existence, settings changes, timestamps, and resource timestamps
  - run `rcc` if needed
  - otherwise touch stale outputs when only the info file is newer
  - generate or touch the wrapper file for multi-config builds
  - persist the new settings hash and release the lock
- `TestResources(...)` lazily computes qrc resource membership with `RccLister` only when inputs were not pre-expanded in the info file.
- `GenerateRcc()` assembles the final `rcc` command and removes partial outputs on failure.

## Dependencies
- Inherits common runtime behavior from `cmQtAutoGenerator`.
- Uses `cmFileLock` to serialize access to per-qrc settings/output state.
- Uses `cmCryptoHash` to compute settings hashes.
- Uses `cmSystemTools::RunSingleCommand`, `cmDuration`, and `cmProcessOutput` for subprocess execution.
- Relies on `RccLister` support from the shared Qt autogen helpers for resource discovery when explicit inputs are absent.

## Integration Points
- Consumes qrc-specific info files emitted by `cmQtAutoGenInitializer::SetupWriteRccInfo()`.
- Produces the generated qrc C++ source and, in multi-config mode, a wrapper source that the outer target compiles instead of configuration-specific filenames directly.
- The lock file and settings file are shared incremental-build coordination artifacts across repeated invocations.

## Risks
- Incremental behavior depends on accurate resource enumeration; if `rcc --list` support or the fallback listing path changes, stale resources may be missed.
- Wrapper generation is only needed in specific multi-config shapes, so that code path is easier to under-test.
- File locking is mandatory for correctness when parallel builds trigger the same qrc workload; lock handling regressions would be expensive.
- The code treats timestamps as authoritative, which can be fragile on coarse or skewed filesystems.

## Test/Build Signals
- Verbose logs record the exact reason a qrc file is rebuilt.
- Missing qrc/resource files, stale executables, failed locks, or failed `rcc` subprocesses all produce explicit runtime errors.
- Settings-file clearing before regeneration is a deliberate crash-safety signal: aborted builds force a full rebuild next time.
