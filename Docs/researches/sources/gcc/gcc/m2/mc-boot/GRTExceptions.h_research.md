# Research: sources/gcc/gcc/m2/mc-boot/GRTExceptions.h

## Purpose
`GRTExceptions.h` defines the public exception-handling ABI consumed by other runtime modules and generated Modula-2 code.

## Important APIs/Data Structures
The header introduces opaque `RTExceptions_EHBlock` and the callback wrapper `RTExceptions_ProcedureHandler`. It declares creation/destruction of exception blocks, handler push/pop operations, exception raising, buffer and number queries, exception-state toggles, and source tracking.

## Control Flow
No executable logic appears here. The API shape implies a current active block plus optional alternate blocks that callers may create, populate, and swap in with `SetExceptionBlock`.

## Dependencies
The only extra module dependency is `GSYSTEM.h`, alongside the generated preamble. The implementation-specific storage layout remains hidden behind the opaque block type.

## Integration Points
`GM2RTS.cc` calls `RTExceptions_Raise`, while consumers that implement `TRY`/`EXCEPT`-style behavior need the block-management and handler APIs. The default catch and source accessors make this header central to diagnostics and unwinding.

## Risks
The ABI is callback driven and globally scoped, but the header does not encode ownership or threading rules. Because `Raise` is `noreturn`, misuse or mismatched handler installation typically becomes a control-flow failure rather than a recoverable error.

## Test/Build Signals
The header is auto-generated and guarded. Link compatibility depends on all users seeing the same opaque-handle and callback-wrapper layout.
