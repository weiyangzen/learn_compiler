# Research: sources/cmake/Source/cmCPackPropertiesGenerator.cxx

## Purpose
Implements a small script generator that writes `set_property(INSTALL ...)` commands for installed files so CPack can reconstruct install-time properties per build configuration.

## Important APIs/Data Structures
- `cmCPackPropertiesGenerator::cmCPackPropertiesGenerator(...)`.
- `GenerateScriptForConfig(std::ostream&, std::string const&, Indent)`.
- `cmInstalledFile::PropertyMapType` and nested `Property` objects with `ValueExpressions`.
- Inherited `cmScriptGenerator` helpers such as `Quote` and `ActionsPerConfig`.

## Control Flow
- The constructor binds the local generator, installed file, and configuration list into the base `cmScriptGenerator`, then sets `ActionsPerConfig = true` so output is emitted per configuration.
- `GenerateScriptForConfig` first evaluates the installed file’s name expression for the active configuration.
- It then iterates over every stored install property and writes one `set_property(INSTALL <file> PROPERTY <name> <values...>)` command.
- Each property value is itself a generator expression object and is evaluated against `LG` and the current configuration before being quoted and written.

## Dependencies
- `cmInstalledFile` for the file name expression and property map.
- `cmGeneratorExpression` objects stored inside property values.
- `cmScriptGenerator` for per-config script generation and shell-safe quoting.

## Integration Points
- Consumed by install/packaging generation code that needs a `CPackProperties.cmake` fragment.
- Bridges install metadata (`cmInstalledFile`) into a generated script artifact CPack can later include.

## Risks
- All output depends on generator-expression evaluation at generation time; malformed or context-sensitive expressions can surface here.
- The implementation assumes install property maps are already validated upstream and does not do defensive filtering.
- Output correctness depends on `Quote` handling paths and values safely for CMake script syntax.

## Test/Build Signals
- Useful tests cover multiple configurations, generated file names, multi-value properties, and property values containing spaces or semicolons.
- Build coupling is low; failures here likely surface as broken or incomplete CPack property scripts rather than compile errors.
