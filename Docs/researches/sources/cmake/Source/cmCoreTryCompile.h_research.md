# Research: sources/cmake/Source/cmCoreTryCompile.h

## Purpose
Declares the reusable core for nested compile probes used by `try_compile` and `try_run`. The header defines the argument/result contracts and the service methods needed to drive scratch builds.

## Important APIs/Data Structures
`cmTryCompileResult` stores the log description, forwarded CMake variables, source and binary directories, output text, exit code, and result-variable metadata. `cmCoreTryCompile` exposes `ParseArgs`, `TryCompileCode`, `IsTemporary`, `CleanupFiles`, `FindOutputFile`, and `WriteTryCompileEventFields`; nested `Arguments` holds every supported keyword and the `SourceType` state machine.

## Control Flow
The class is designed for a two-step workflow: parse command arguments into `Arguments`, then execute `TryCompileCode` with a target type. Helper methods support generated-source emission, temporary-directory cleanup, output-artifact lookup, and configure-log serialization.

## Dependencies
Uses `cmArgumentParser` types, `cmList`, `cmStateTypes`, and `cm::optional`/`cm::string_view`. It forward-declares `cmMakefile`, `cmConfigureLog`, and range utilities to keep compile-time dependencies bounded.

## Integration Points
Consumers are the command implementations for `try_compile` and `try_run`. The result structure is also tailored to configure-log writers and other outer-layer diagnostics that need structured probe metadata.

## Risks
The `Arguments` struct is effectively part of an internal command ABI, so adding keywords or changing defaults has cross-file impact. The comment that some try-run fields must stay in sync with warning logic is a maintenance signal that callers and diagnostics can drift if updated separately.

## Test/Build Signals
Most behavior is implemented in the `.cxx`, but this header exposes the observable surface that command tests exercise. Compilation failures here would typically indicate parser contract or type-shape changes that ripple into multiple command sources.
