# Research: sources/cmake/Source/CPack/WiX/cmWIXShortcut.h

## Purpose
Declares the lightweight data structures used to collect shortcut requests before WiX XML emission.

## Important APIs/Data Structures
- `cmWIXShortcut` stores shortcut label and working-directory id.
- `cmWIXShortcuts::Type` distinguishes start-menu, desktop, and startup shortcuts.
- Nested map types group shortcuts by type and target file id.
- Public methods support insertion, emptiness checks, emission, type summarization, and property-derived creation.

## Control Flow
The header expresses a two-phase workflow: collect shortcut intent during file discovery, then emit it later into dedicated WiX components.

## Dependencies
Depends on STL containers, `cmInstalledFile`, and a forward declaration of `cmWIXFilesSourceWriter`.

## Integration Points
Shared between the main WiX generator and the WiX files writer. It is the data handoff object for shortcut-related behavior.

## Risks
Because the structure is mostly generic maps and vectors, ordering and duplication semantics are left to callers. Any change in id/key conventions would affect multiple generator steps.

## Test/Build Signals
Header-only structural signal. Runtime validation needs generated shortcut XML and installer behavior checks.
