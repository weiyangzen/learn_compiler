# Research: sources/cmake/Source/cmMessenger.h

## Purpose
Declares the message-routing component that turns CMake diagnostics into formatted output, while optionally tracking SARIF results and debugger adapters.

## Important APIs/data structures
- Primary APIs: `IssueMessage`, `IssueDiagnostic`, `DisplayMessage`, `SetTopSource`, `PrintBacktraceTitle`.
- Optional integrations:
  `GetSarifResultsLog()` outside bootstrap builds,
  `SetDebuggerAdapter()` when debugger support is compiled.
- State: optional `TopSource`, optional SARIF log, optional debugger adapter.

## Control flow
- The interface separates policy-aware diagnostic issuance (`IssueDiagnostic`) from direct display (`DisplayMessage`).
- `SetTopSource` suggests that path rewriting is a configurable concern rather than baked into each call site.

## Dependencies
- Depends on diagnostic categories/context, listfile backtraces, message-type enums, and `cm::optional`.
- Forward-declares `cmStateSnapshot` and conditionally includes SARIF/debugger types.

## Integration points
- Shared utility used broadly by the CMake runtime to centralize formatting and routing of diagnostics.
- SARIF getter exposes machine-readable results to higher-level consumers after message emission.

## Risks
- Header is a cross-cutting contract; changes propagate to many message-producing subsystems.
- Conditional members for bootstrap/debugger builds mean feature parity varies by build configuration.

## Test/build signals
- Build signals include successful compilation in bootstrap and non-bootstrap configurations.
- Runtime tests should confirm that direct display, diagnostic-action routing, top-source path trimming, and optional debugger/SARIF features behave consistently.
