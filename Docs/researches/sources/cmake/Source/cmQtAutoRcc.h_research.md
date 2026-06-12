# Research: sources/cmake/Source/cmQtAutoRcc.h

## Purpose
This header exposes the public runtime entry point for the AUTORCC executor used by `cmake -E cmake_autorcc`.

## Important APIs/Data Structures
- Declares one function:
  - `bool cmQtAutoRcc(cm::string_view infoFile, cm::string_view config, cm::string_view executableConfig);`
- The parameter layout mirrors the moc/uic runtime entry point and carries:
  - qrc-specific metadata file path
  - active build configuration
  - executable-selection configuration for cross-config execution

## Control Flow
- The header indicates a façade-style runtime API rather than a directly exposed class.
- The explicit `config` and `executableConfig` split implies that generated build rules can ask autorcc to interpret outputs and tool paths under different configuration contexts.

## Dependencies
- Depends only on `cm/string_view` and CMake's configuration header.
- Keeps all incremental, locking, and subprocess logic confined to the implementation file.

## Integration Points
- Called from generated custom commands/utility targets built by `cmQtAutoGenInitializer`.
- Consumes the `AutoRcc_*_Info.json` schema and routes through the shared `cmQtAutoGenerator` runtime lifecycle.

## Risks
- As with the moc/uic header, most risk is hidden contract drift rather than API complexity.
- Cross-config correctness depends on callers supplying the right `executableConfig`, but the header itself cannot enforce that invariant.

## Test/Build Signals
- The boolean-returning façade is a direct integration boundary for testing `cmake -E cmake_autorcc` success and failure paths.
- Signature parity with `cmQtAutoMocUic(...)` signals a consistent runtime command-dispatch convention across autogen tools.
