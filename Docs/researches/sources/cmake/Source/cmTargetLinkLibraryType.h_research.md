# Research: sources/cmake/Source/cmTargetLinkLibraryType.h

## Purpose
Defines the small enum used to tag link-library entries with configuration intent.

## Important APIs/Data Structures
`cmTargetLinkLibraryType` has three values: `GENERAL_LibraryType`, `DEBUG_LibraryType`, and `OPTIMIZED_LibraryType`.

## Control Flow
The enum itself has no control flow, but command parsers such as `target_link_libraries` convert user keywords into these values and later feed them into generator-expression encoding.

## Dependencies
This header is standalone and intentionally minimal.

## Integration Points
Used directly by `cmTarget`, `cmTargetLinkLibrariesCommand`, and any code that needs to preserve whether a library was attached generally or for debug/optimized cases.

## Risks
This enum underpins user-visible link semantics. Reordering values or changing names would break command parsing and any serialized assumptions in diagnostics or property transformations.

## Test/Build Signals
Compile-time inclusion is the main local signal. Behavioral coverage comes from link-command tests that verify `debug` and `optimized` keywords end up on the correct generated link line.
