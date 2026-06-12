# Research: sources/cmake/Source/CPack/IFW/cmCPackIFWCommon.h

## Purpose
Declares the shared helper base class used by CPack’s Qt Installer Framework generator components.

## Important APIs/Data Structures
- Class `cmCPackIFWCommon`.
- Public query helpers:
  `GetOption`,
  `IsOn`,
  `IsSetToOff`,
  `IsSetToEmpty`,
  `IsVersionLess`,
  `IsVersionGreater`,
  `IsVersionEqual`.
- Static overloads `ExpandListArgument(... std::map<...>&)` and `ExpandListArgument(... std::multimap<...>&)`.
- Member `cmCPackIFWGenerator* Generator`.
- Protected writer `WriteGeneratedByToStrim(cmXMLWriter&) const`.
- Logging macro `cmCPackIFWLogger(logType, msg)`.

## Control Flow
- This header itself has no runtime flow, but it defines the common interface surface and logging pattern used by IFW generator subclasses.

## Dependencies
- Forward declarations for `cmCPackIFWGenerator` and `cmXMLWriter`.
- Includes `cmValue.h`, `cmConfigure.h`, and STL `map`/`string`.

## Integration Points
- Included by IFW generator implementation classes to share generator-option access, version checks, list expansion, XML comment emission, and structured logging.
- The logger macro routes through `Generator->Logger` when a generator instance is present.

## Risks
- The protected method name `WriteGeneratedByToStrim` contains a spelling typo, so call sites must match the typo exactly.
- The `Generator` raw pointer is nullable; all helpers must be null-safe.
- The logger macro depends on the surrounding class exposing `Generator`.

## Test/Build Signals
- Compile-time signal only: consumers must link against the implementation in `cmCPackIFWCommon.cxx`.
