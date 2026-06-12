# Research: sources/cmake/Source/cmCustomCommandTypes.h

## Purpose
Collects small enums that classify custom-command attachment points and origin. It provides shared terminology for command and target-generation code.

## Important APIs/Data Structures
The file defines `cmCustomCommandType` with `PRE_BUILD`, `PRE_LINK`, and `POST_BUILD`; `cmCommandOrigin` with `Project` and `Generator`; and `cmObjectLibraryCommands` with `Reject` and `Accept`.

## Control Flow
There is no executable logic. Callers branch on these enums to choose how and whether custom commands are accepted or emitted.

## Dependencies
Only includes `cmConfigure.h` and `<string>`, though the enums themselves are standalone. This keeps the type definitions broadly reusable.

## Integration Points
These enums are consumed by target command-parsing code and generator backends that need to distinguish user-authored versus synthesized commands or decide object-library compatibility.

## Risks
The semantics of each enum value are distributed across the codebase, so adding values requires auditing many switch statements. There is also no self-documenting behavior beyond the enum names.

## Test/Build Signals
Coverage comes indirectly from command and generator tests that exercise the corresponding cases. Missing switch updates would often surface as compiler warnings or behavior regressions rather than direct errors here.
