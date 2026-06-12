# Research: sources/cmake/Source/cmXCode21Object.cxx

## Purpose
Implements Xcode-project object printing behavior tailored to schema version 21, mainly by generating human-readable section comments and sectioned object listings.

## Important APIs/Data Structures
- Constructor sets `Version = 21` on the inherited `cmXCodeObject`.
- `PrintComment` derives a display comment from the `name` attribute if one has not already been assigned.
- The two `PrintList` overloads print objects grouped by `PBXType` into `/* Begin ... section */` blocks.

## Control Flow
`PrintComment` lazily computes the comment, strips quotes, and emits `/* comment */` only when non-empty. The typed `PrintList` first checks whether at least one object of the requested `PBXType` exists before emitting section delimiters. The top-level `PrintList` then prints the known PBX sections in a fixed order inside the enclosing `objects = { ... }` block.

## Dependencies
- Inherits the base object model from `cmXCodeObject`.
- Uses `cmSystemTools::ReplaceString` for comment cleanup.

## Integration Points
This file changes only serialization format, so it integrates where CMake emits modern Xcode project files and needs deterministic section ordering/comments compatible with newer Xcode expectations.

## Risks
The fixed section order must stay aligned with the object types CMake emits; missing a new type would silently exclude its section-specific wrapper. Comment derivation depends on a `"name"` attribute being present and meaningful.

## Test/Build Signals
Tests should compare generated project output for version-21 formatting, including grouped sections and inline comments for named objects. Build risk is low because the logic is formatting-focused.
