# Research: sources/cmake/Source/cmQtAutoGenerator.h

## Purpose
This header declares the shared runtime base class for Qt autogen executables. It defines the common logging, JSON metadata reading, filesystem helpers, and the virtual interface that specialized moc/uic and rcc runners implement.

## Important APIs/Data Structures
- `cmQtAutoGenerator : public cmQtAutoGen` is the abstract base.
- Nested `Logger` exposes:
  - verbosity and color configuration
  - `Info(...)`, `Warning(...)`, `Error(...)`, and `ErrorCommand(...)`
  - mutex-protected output suitable for multithreaded workers
- `ProjectDirsT` stores source/binary root and current source/binary directories.
- Static file helpers: `MakeParentDirectory`, `FileRead`, `FileWrite`, `FileDiffers`.
- Nested `InfoT` wraps parsed JSON and provides typed getters plus config-aware lookup helpers.
- Protected virtual contract:
  - `InitFromInfo(InfoT const&)`
  - `Process()`
- Private runtime state stores generator type, logger, selected info/config names, info-file timestamp, and project directories.

## Control Flow
- The header makes the class design explicit: callers invoke `Run(...)`, the base parses shared metadata, and derived classes implement initialization plus processing.
- `InfoT` encapsulates schema validation so subclasses operate on validated data instead of raw JSON.
- The protected `Log()` accessor is the main subclass service for diagnostics.

## Dependencies
- Uses `cmFileTime` for incremental build decisions.
- Uses `cm3p/json::Value` for parsed info representation.
- Uses `cmQtAutoGen` enums and config helpers.
- Requires standard threading and container headers because logging and JSON extraction are shared infrastructure.

## Integration Points
- This interface is the stable contract between generator-time metadata writers and runtime executables.
- Any new autogen runtime mode would inherit this class and receive the same info-file parsing and logging semantics.
- `ProjectDirsT` and `MessagePath(...)` are the bridge from raw absolute paths to user-facing diagnostics.

## Risks
- The base class owns the schema access primitives, so bugs here affect every runtime autogen mode.
- `Run(...)` is non-virtual and centralizes lifecycle ordering; subclasses must conform to its assumptions.
- Because `InfoT` exposes both config-specific and generic getters, callers can accidentally choose the wrong schema form if metadata evolves.

## Test/Build Signals
- The abstract methods define the minimum observable runtime contract for derived classes.
- Static file helpers and `InfoT` accessors are natural low-level test seams for error handling and incremental-rebuild behavior.
