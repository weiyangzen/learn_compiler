# Research: sources/cmake/Source/cmDiagnosticContext.cxx

## Purpose
Implements recording of the effective diagnostic action state for a specific backtrace context.

## Important APIs/Data Structures
- `cmDiagnosticContext::RecordDiagnostic(cmDiagnosticCategory, cmStateSnapshot const&)`.
- Stores results in `DiagnosticState` and flips `HasState`.

## Control Flow
The method queries the current state's configured action for the given diagnostic category and caches it in the context object. It also records that the context now has associated state.

## Dependencies
Depends on `cmStateSnapshot` and the declarations in `cmDiagnosticContext.h`.

## Integration Points
This method is used when diagnostics need to preserve not only a backtrace but also the warning/error policy that was active when the context was captured.

## Risks
The implementation is small, but it assumes `state.GetDiagnostic(category)` is stable and meaningful at capture time. Consumers must understand that only categories explicitly recorded are guaranteed present in the map.

## Test/Build Signals
Unit tests should verify that captured contexts preserve per-category actions and that `HasState` becomes true after recording.
