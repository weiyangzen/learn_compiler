# Research: sources/gcc/gcc/m2/gm2-libs/RTExceptions.def

## Purpose

Runtime exception block manager that lets GNU Modula-2 code create exception contexts, install handlers, record structured error text, and choose between immediate halt behavior and throw-based propagation.

## Important APIs/Data Structures

- `EHBlock` is the opaque handle representing one exception context.
- `Raise` records the exception metadata and transfers control to the active handler path.
- `SetExceptionBlock`, `GetExceptionBlock`, and `GetBaseExceptionBlock` manage which exception context is currently active.
- `PushHandler` and `PopHandler` attach or remove per-number handlers inside a block.
- `GetTextBuffer`, `GetTextBufferSize`, `GetNumber`, `SetExceptionSource`, and `GetExceptionSource` expose the stored diagnostic state.
- `BaseExceptionsThrow`, `DefaultErrorCatch`, `IsInExceptionState`, `SetExceptionState`, and `SwitchExceptionState` control global exception delivery behavior.

## Control Flow

The intended flow is `InitExceptionBlock` -> `PushHandler` registrations -> `SetExceptionBlock` to make the block active -> `Raise` on error -> handler inspection of stored number/text/source -> `PopHandler`/`KillExceptionBlock` during teardown. `BaseExceptionsThrow` flips the integration mode so language exceptions route through the exception state instead of halting immediately.

## Dependencies

- `FROM SYSTEM IMPORT ADDRESS ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- The explicit export list marks this file as a stable surface that other gm2-libs modules or compiler-generated code can bind to directly.
- The presence of raw `ADDRESS` parameters indicates direct runtime or FFI integration points rather than purely type-safe Modula-2 composition.

## Risks

- The handler API is stateful and globally active via `SetExceptionBlock`, so nesting and reentrancy behavior are critical but not visible from the definition alone.
- Message text is stored through raw `ADDRESS` buffers, which makes ownership, lifetime, and buffer-size assumptions part of the runtime contract.
- Exception-state toggles (`SetExceptionState`, `SwitchExceptionState`) expose hidden global state that can be left inconsistent if callers do not restore prior values.

## Test/Build Signals

The interface exposes explicit exception-state transitions and a noreturn `Raise`, so meaningful tests would exercise nested handlers, source tracking, default catch behavior, and the switch between halt-based and throw-based exception delivery.
