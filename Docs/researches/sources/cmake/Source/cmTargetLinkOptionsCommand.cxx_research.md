# Research: sources/cmake/Source/cmTargetLinkOptionsCommand.cxx

## Purpose
Implements `target_link_options(...)`, the link-stage analogue of compile-options handling.

## Important APIs/Data Structures
Defines `TargetLinkOptionsImpl` over `cmTargetPropCommandBase`. Direct content is joined with `cmList::to_string` and stored through `cmTarget::InsertLinkOption`.

## Control Flow
The top-level command enables `PROCESS_BEFORE` and defers to the base parser. Each direct scope block becomes one backtrace-tagged entry inserted at the requested position. Interface propagation uses inherited `INTERFACE_LINK_OPTIONS` behavior.

## Dependencies
Depends on `cmTarget`, `cmList`, `cmListFileCache`, and the shared parser base.

## Integration Points
Writes into target link-option usage requirements that later inform link-line generation.

## Risks
The file is simple, so most risk comes from shared-base behavior and later generator interpretation of semicolon-joined option groups.

## Test/Build Signals
Tests should confirm `BEFORE` ordering, interface propagation, and missing-target diagnostics.
