# Research: sources/cmake/Source/cmDocumentation.h

## Purpose
Declares the documentation engine used by CMake-family executables to parse help-related command-line options and render documentation sections or manuals.

## Important APIs/Data Structures
- `cmDocumentation::Type` enumerates usage, version, manual-listing, one-item help, full help, and deprecated custom-module modes.
- Main APIs: `CheckOptions`, `PrintRequestedDocumentation`, `PrintDocumentation`, `SetName`, `SetSection`, `AppendSection`, `PrependSection`, and the `add*StandardDocSections` helpers.
- Internal storage: `AllSections`, `RequestedHelpItems`, `CurrentArgument`, and `cmDocumentationFormatter Formatter`.

## Control Flow
The interface splits argument discovery from rendering. Clients can build custom sections, call `CheckOptions` to collect requests, then render those requests through a chosen output stream.

## Dependencies
Depends on maps, vectors, `cmDocumentationFormatter`, `cmDocumentationSection`, and the `cmDocumentationEntry` struct.

## Integration Points
Shared across CMake, CTest, and CPack, with dedicated helpers for each tool's standard sections. The type system also ties directly to manual/help subcommands implemented in the `.cxx`.

## Risks
The API mixes on-disk manual rendering with in-memory sections, so callers must understand which output paths depend on external Help files. Some deprecated help modes are preserved only for compatibility.

## Test/Build Signals
The large `Type` enum and section-manipulation surface suggest wide CLI integration coverage. Tests should ensure standard sections are registered and option parsing returns the expected help request sequence.
