# Research: sources/gcc/gcc/m2/gm2-compiler/M2Error.def

## Purpose
This module is the frontend's structured diagnostic layer. It builds, chains, scopes, colors, buffers, and flushes errors, warnings, and notes before handing them to the emission backend.

## Important APIs/Data Structures
The two key opaque handles are `Error` and `ErrorScope`. The API spans fatal reporting (`InternalError`, `ErrorAbort0`), immediate formatted reporting (`WriteFormat0..3`, `WarnFormat0..1`), structured error creation and mutation (`NewError`, `NewWarning`, `NewNote`, `ChainError`, `MoveError`, `KillError`, `SetColor`, `ErrorFormat0..3`, `ErrorString`), token-targeted queued messages (`ErrorStringAt*`, `WarnStringAt*`), flushing (`FlushErrors`, `FlushWarnings`), and scope management (`Enter*Scope`, `DepthScope`, `GetAnnounceScope`, `Default*`, `EnterErrorScope`, `LeaveErrorScope`, `GetCurrentErrorScope`, `ResetErrorScope`).

## Control Flow
Callers can either emit simple current-token diagnostics immediately or construct richer error handles, attach formatted or colored text, chain related notes, and flush later. Scope tracking is explicit and stack-like, allowing diagnostics to mention changing module or procedure context across passes.

## Dependencies
It imports `SYSTEM.BYTE` for printf-like argument arrays, `DynamicStrings.String` for buffered messages, and `NameKey.Name` for scope names.

## Integration Points
This module is the main consumer-facing diagnostic API used by semantic and parsing code. It integrates upward with color helpers and downward with `M2Emit` or equivalent backend output.

## Risks
It is both stateful and central. Buffered diagnostics, scope stacks, delayed string ownership, and chained notes all create lifetime and ordering risks. The distinction between flushing errors and warnings also affects whether compilation continues or aborts.

## Test/Build Signals
Strong signals are correct token positioning, correct chaining of notes to primary diagnostics, correct scope-announcement text, and correct abort/continue behavior after flushing. Because many passes depend on this module, regressions here typically have broad visible impact.
