# Research: sources/cmake/Source/cmDiagnosticContext.h

## Purpose
Declares a lightweight object that bundles a listfile backtrace with captured diagnostic-policy state.

## Important APIs/Data Structures
- Constructor optionally takes a `cmListFileBacktrace`.
- `RecordDiagnostic(...)` captures effective actions.
- Accessor `GetBacktrace()`.
- Stored fields: `Backtrace`, `cmDiagnostics::DiagnosticMap DiagnosticState`, and `HasState`.

## Control Flow
The object can start as just a backtrace and later be enriched with diagnostic state through `RecordDiagnostic`. `cmMessenger` is declared a friend, indicating messaging infrastructure reads the protected cached state directly.

## Dependencies
Depends on `cmDiagnostics.h` and `cmListFileCache.h`, and forward declares `cmStateSnapshot`.

## Integration Points
This type supports issuing diagnostics with the same contextual policy and location data that existed when the context was captured.

## Risks
`DiagnosticMap` is a full array of category actions, but `HasState` indicates whether it is meaningful. Consumers must check that flag instead of assuming state is populated.

## Test/Build Signals
The interface is small and stable. Tests should cover move/copy behavior, preserved backtraces, and interaction with messenger/diagnostic emission code.
