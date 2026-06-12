# Research: sources/cmake/Source/CPack/cmCPackComponentGroup.h

## Purpose
Declares the generic CPack component model used by multiple generators, including component groups and installation types.

## Important APIs/Data Structures
- `cmCPackInstallationType` describes named installation presets.
- `cmCPackComponent` stores name/display metadata, grouping, required/hidden/default/downloaded flags, dependency links, installed file lists, and size helpers.
- `cmCPackComponentGroup` models hierarchical component grouping with display and expansion metadata.
- `cmCPackInstallCMakeProject` captures one `CPACK_INSTALL_CMAKE_PROJECTS` tuple plus resolved component/install-type links.

## Control Flow
This header is mostly data modeling. Runtime control flow lives in generators that traverse component/group hierarchies or query size/dependency information from these structures.

## Dependencies
Only basic STL types and forward declarations; the model is intentionally reusable across many generators.

## Integration Points
Referenced by IFW, WiX, archive, and other CPack generators whenever component-based packaging is enabled.

## Risks
These structures carry mutable graph relationships via raw pointers and vectors, so ownership and ordering are external concerns. Many generators assume invariants like stable component names and valid dependency pointers.

## Test/Build Signals
Changes here are high impact because many packaging backends share this model. Integration regressions can surface far from this header.
