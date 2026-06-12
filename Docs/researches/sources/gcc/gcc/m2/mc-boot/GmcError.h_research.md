# Research: sources/gcc/gcc/m2/mc-boot/GmcError.h

## Purpose

`GmcError.h` publishes the bootstrap compiler's diagnostic API. It gives parsers and semantic passes a common way to create token-based warnings/errors, chain related diagnostics, emit formatted messages, and force fatal termination when necessary.

## Important APIs/data structures

- `typedef void *mcError_error`
  - Opaque diagnostic handle used to build compound messages.
- Immediate fatal/reporting APIs
  - `mcError_internalError`, `mcError_writeFormat0/1/2/3`, `mcError_warnFormat0/1`, `mcError_errorAbort0`.
- Handle-based APIs
  - `mcError_newError`, `mcError_newWarning`, `mcError_chainError`, `mcError_errorFormat0/1/2/3`, `mcError_errorString`.
- Token-positioned convenience APIs
  - `mcError_errorStringAt`, `mcError_errorStringAt2`, `mcError_errorStringsAt2`, `mcError_warnStringAt`, `mcError_warnStringAt2`, `mcError_warnStringsAt2`.
- Flush APIs
  - `mcError_flushErrors`, `mcError_flushWarnings`.

## Control flow

The interface supports two styles:

1. Fire-and-forget diagnostics tied to the current token through `writeFormat*` and `warnFormat*`.
2. Explicit handle creation/chaining for more structured diagnostics spanning multiple tokens.

Later, caller-controlled flush points decide whether warnings are printed alone or fatal errors terminate compilation.

## Dependencies

- `GSYSTEM.h`
- `GDynamicStrings.h`
- Standard generated support headers and `bool`.

The implementation adds the stronger dependency on lexical source tracking.

## Integration points

- Included by parser passes, semantic passes, and debug helpers.
- `GmcComp.cc` is a major caller because it flushes diagnostics after every compilation pass.
- The opaque handle type lets modules build detailed messages without knowing storage layout.

## Risks

- Since fatal termination is deferred until `mcError_flushErrors` or `mcError_errorAbort0`, callers must respect the flush protocol or compilation may continue too far.
- The API mixes current-token convenience functions with explicit token APIs, so misuse can attach diagnostics to the wrong source location.
- String ownership for `DynamicStrings_String` arguments follows implementation conventions rather than obvious C ownership rules.

## Test/build signals

- Compile-time success checks shared string and boolean types.
- Link-time success requires the implementation in `GmcError.cc`.
- Integration tests should verify pass-boundary flushing, current-token attribution, chained errors, and warning-only continuation.
