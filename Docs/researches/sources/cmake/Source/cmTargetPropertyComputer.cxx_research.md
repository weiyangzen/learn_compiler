# Research: sources/cmake/Source/cmTargetPropertyComputer.cxx

## Purpose
Provides the shared diagnostic emitted when callers try to read deprecated/non-portable target location properties directly.

## Important APIs/Data Structures
The file only defines `cmTargetPropertyComputer::IssueLocationPropertyError`, which formats a fatal error steering callers toward target names or `$<TARGET_FILE>`.

## Control Flow
When `GetProperty` logic in the header decides a requested property is `LOCATION`-like on a non-imported target, this helper emits the configure-time error.

## Dependencies
Depends on `cmMakefile` for message emission and `cmMessageType` for the fatal severity.

## Integration Points
Paired with the templated logic in `cmTargetPropertyComputer.h`. It is indirectly exercised by `cmTarget::GetComputedProperty` and any code path reading `LOCATION`, `LOCATION_<CONFIG>`, or `<CONFIG>_LOCATION`.

## Risks
The helper is small, but its wording is user-facing migration guidance. Incorrect severity or message text would affect compatibility and test expectations around deprecated property access.

## Test/Build Signals
The main signal is a negative test reading forbidden location properties from non-imported targets. Build-time coverage is otherwise trivial.
