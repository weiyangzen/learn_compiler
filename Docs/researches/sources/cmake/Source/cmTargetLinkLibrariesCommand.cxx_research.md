# Research: sources/cmake/Source/cmTargetLinkLibrariesCommand.cxx

## Purpose
Implements `target_link_libraries(...)`, including plain and keyword signatures, link-type specifiers, remote-directory policy behavior, and interface propagation.

## Important APIs/Data Structures
The file defines `ProcessingState` for parser mode and helper struct `TLL`, which owns the active `cmMakefile`, destination `cmTarget`, remote-linking policy flags, and the set of properties that need directory-id wrappers. `cmTargetLinkLibraryType` encodes `general`/`debug`/`optimized` specifiers.

## Control Flow
The top-level command validates the left-hand target, rejects aliases, symbolic targets, and utility targets, then walks arguments with a state machine. It recognizes signature keywords (`INTERFACE`, `PUBLIC`, `PRIVATE`, `LINK_INTERFACE_LIBRARIES`, `LINK_PUBLIC`, `LINK_PRIVATE`), accumulates generator-expression fragments across semicolon-split argv pieces, and pairs link-type specifiers with the next library token. `TLL::HandleLibrary` enforces that interface and imported libraries are used only with `INTERFACE`, rejects mixed plain/keyword signatures, optionally blocks cross-directory mutation under `CMP0079`, appends to `LINK_LIBRARIES`, and then writes `INTERFACE_LINK_LIBRARIES` according to scope rules. For static/object libraries, private links are wrapped in `$<LINK_ONLY:...>` when needed.

## Dependencies
Depends on `cmExecutionStatus`, `cmGlobalGenerator`, `cmGeneratorExpression`, `cmTarget`, `cmPolicies`, `cmDiagnostics`, `cmSystemTools`, and state/type helpers.

## Integration Points
This is the main producer of `LINK_LIBRARIES` and `INTERFACE_LINK_LIBRARIES` target properties. It also records target-link-library signature traces inside `cmTarget`, enabling later diagnostics when a project mixes plain and keyword forms.

## Risks
The parser is stateful and compatibility-sensitive. Cross-directory behavior is governed by `CMP0079`, and link propagation semantics differ by target type and keyword mode. Incorrect genex token accumulation would corrupt libraries containing semicolons inside expressions. The file also handles imported/interface restrictions directly, so regressions can change script-level validity.

## Test/Build Signals
This file has a large negative-test surface: alias targets, wrong keyword placement, missing library after `debug`/`optimized`, mixed signatures, remote linking, and interface-only restrictions. Positive tests should cover keyword propagation, private static/object interface wrapping, and generator-expression argument reconstruction.
