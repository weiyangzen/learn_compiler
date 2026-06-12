# Research: sources/cmake/Templates/MSBuild/FlagTables/v11_Link.json

## Purpose
This file defines the Visual Studio 2012 (`v11`) MSBuild flag table for the linker. It extends the `v10` linker mapping with newer toolset concepts while staying in the same declarative schema.

## Important APIs/data structures
- The top-level JSON array contains 166 entries and 90 distinct property names.
- Each entry uses `name`, `switch`, `comment`, `value`, and `flags`.
- In addition to the large `v10` property surface, `v11` includes properties such as `GenerateWindowsMetadata`, `WindowsMetadataSignHash`, and `SignHash`, reflecting Windows Runtime and metadata-signing era features.
- `flags` include `UserValue`, `UserRequired`, `SemicolonAppendable`, `SpaceAppendable`, `CaseInsensitive`, `Continue`, and `UserIgnored`.

## Control flow
- The file is static data only.
- External consumers choose matching linker entries and then assign defaults, enum states, or appended payloads into an MSBuild linker model.
- Empty-switch rows continue to encode “not set” states, which is important for round-tripping project settings that distinguish default from explicit false.

## Dependencies
- The table depends on the shared JSON-driven linker option parser/emitter.
- Switch meanings align with the VS 2012 linker and Windows metadata toolchain additions.

## Integration points
- It is a core input to CMake’s Visual Studio generator for `v11` executables, DLLs, and other link-producing targets.
- The WinMD-related properties show integration with the broader Windows Store/WinRT project model introduced in this era.

## Risks
- The large table size and version-specific additions increase the chance of silent configuration drift if consumers do not fully support the new properties.
- Case-insensitive and multi-token switches require careful parser behavior to avoid accidental misclassification.

## Test/build signals
- No direct tests are present in the file.
- Downstream signals include correct generation of linker XML for WinMD/UAC/LTCG settings and stable reproduction of `v11` linker command lines.
