# Research: sources/cmake/Source/cmQtAutoMocUic.h

## Purpose
This header provides the public runtime entry point for the moc/uic executor used by `cmake -E cmake_autogen`.

## Important APIs/Data Structures
- Declares a single function:
  - `bool cmQtAutoMocUic(cm::string_view infoFile, cm::string_view config, cm::string_view executableConfig);`
- The API shape mirrors the base runtime protocol used throughout the autogen subsystem:
  - `infoFile` identifies the generated JSON metadata
  - `config` selects the build configuration the metadata should be interpreted under
  - `executableConfig` exists for cross-config/better-graph cases where the tool executable may come from a different configuration

## Control Flow
- The header itself is minimal, but the signature shows that callers do not interact with classes directly.
- Invocation is designed as a thin façade over an internal runtime object that performs info-file loading and processing.
- The separate `config` and `executableConfig` parameters are the strongest clue that multi-config and cross-config execution are first-class concerns.

## Dependencies
- Depends only on `cm/string_view` and CMake's configuration header.
- Keeps implementation details out of the public interface, reducing compile-time coupling.

## Integration Points
- Used by the `cmake -E` command dispatch that launches the automoc/autouic runtime.
- Consumes the metadata emitted by `cmQtAutoGenInitializer::SetupWriteAutogenInfo()`.
- Matches the shared lifecycle implemented by `cmQtAutoGenerator::Run(...)`.

## Risks
- The API is simple, so most risk is contract drift: if the info-file schema or config-selection rules change, callers still see the same signature and can misinvoke it.
- `executableConfig` is easy to ignore conceptually, but the paired implementation depends on it for correct cross-config tool resolution.

## Test/Build Signals
- A boolean return value indicates command-dispatch success/failure and makes this a clean integration-test seam for runtime autogen behavior.
- The three-argument interface aligns directly with generated custom-command invocations from the generator phase.
