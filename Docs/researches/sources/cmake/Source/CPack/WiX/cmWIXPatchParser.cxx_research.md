# Research: sources/cmake/Source/CPack/WiX/cmWIXPatchParser.cxx

## Purpose
Parses `CPACK_WIX_PATCH_FILE` XML into an in-memory fragment tree keyed by fragment id.

## Important APIs/Data Structures
- Patch-node model: `cmWIXPatchNode`, `cmWIXPatchText`, and `cmWIXPatchElement`.
- `StartElement()` enforces the `CPackWiXPatch` / `CPackWiXFragment` schema and builds nested element trees.
- `StartFragment()` extracts the mandatory fragment `Id` and stores root attributes.
- `CharacterDataHandler()` preserves non-whitespace text nodes inside fragments.
- `ReportError()` and `ReportValidationError()` turn parser/schema issues into CPack log errors and invalidate the parse.

## Control Flow
The parser moves through three explicit states: document start, fragment list, and inside-fragment. Once inside a fragment it pushes nested elements onto `ElementStack`, captures attributes/text, and pops as elements close. Duplicate fragment ids and missing root/id markers are treated as validation errors.

## Dependencies
Built on `cmXMLParser`, Expat APIs for line/column reporting, and STL containers/ownership types.

## Integration Points
Consumed only by `cmWIXPatch::LoadFragments()`, which relies on the fragment map populated here.

## Risks
Whitespace-only text is dropped, so patches cannot depend on exact formatting. Validation is custom and narrow; malformed but superficially similar XML will fail the run. Because fragment ids are the external contract, duplicate or mistyped ids are critical errors.

## Test/Build Signals
Good parser-level integration target: valid patch trees, duplicate ids, missing ids, unexpected root elements, and nested text/attribute preservation.
