# Research: sources/cmake/Source/cmMSVC60LinkLineComputer.h

## Purpose
This header declares the specialized link-line computer used for MSVC 6.0 compatibility. It advertises a single override on top of the generic link-line computation base class.

## Important APIs/Data Structures
- The constructor takes a `cmOutputConverter*` and `cmStateDirectory const&`, matching the standard link-line-computer initialization pattern.
- `ConvertToLinkReference(...)` is the only overridden behavior.
- Copy and assignment are deleted, which is consistent with small service objects that should not be duplicated implicitly.

## Control Flow
- The declaration shows this class is intentionally minimal: initialize base state, then specialize only link-reference conversion.
- There is no additional member state, so behavior depends entirely on the override implementation and base-class facilities.

## Dependencies
- Inherits from `cmLinkLineComputer`.
- References `cmOutputConverter` and `cmStateDirectory`.

## Integration Points
- Fits into the link-command generation path for Visual Studio or legacy MSVC generators that need the workaround.
- Reuses the broader output-conversion and state-directory services from the base class.

## Risks
- The class’s value is entirely in one override, so accidental fallback to the base class or incorrect factory selection would erase the compatibility behavior.
- No local state means there is little room for contextual tuning if more MSVC 6.0 quirks are discovered.

## Test/Build Signals
- Tests should assert that the correct subclass is selected for MSVC 6.0 contexts and that `ConvertToLinkReference(...)` changes paths with spaces as intended.
- Because the class is tiny, end-to-end link-line snapshots are likely more valuable than unit tests alone.
