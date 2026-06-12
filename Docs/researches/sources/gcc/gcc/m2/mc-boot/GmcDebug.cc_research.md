# Research: sources/gcc/gcc/m2/mc-boot/GmcDebug.cc

## Purpose

`GmcDebug.cc` implements a tiny internal debugging layer for the bootstrap compiler: a fatal assertion helper and a conditional debug-text printer gated by compiler options.

## Important APIs/data structures

- `mcDebug_assert(bool q)`
  - Triggers `mcError_internalError` with a fixed source location string when `q` is false.
- `mcDebug_writeDebug(const char *a_, unsigned int _a_high)`
  - Copies an open-array-style string into a local buffer and prints it only when `mcOptions_getInternalDebugging()` is enabled.

There is no persistent state in the module.

## Control flow

1. Assertions call `mcDebug_assert`.
2. On success, nothing happens.
3. On failure, `mcError_internalError` is invoked and execution terminates through the fatal diagnostic path.

For debug printing:

1. The caller passes a generated open-array string plus length.
2. The function copies it into a local C buffer.
3. If internal debugging is enabled, it writes the string and newline through `StrIO`.

## Dependencies

- `GStrIO.h`
  - Actual debug output sink.
- `GmcOptions.h`
  - Runtime switch for internal debugging output.
- `GmcError.h`
  - Fatal assertion path.

## Integration points

- `GmcComment.cc`, `GmcLexBuf.cc`, `Glists.cc`, and other runtime helpers use `mcDebug_assert` for invariant checks.
- Any module needing ad hoc tracing can use `mcDebug_writeDebug` without directly querying options.

## Risks

- Assertion failures report a fixed generator-source location from `mcDebug.mod`, not the actual call site, so debugging still depends on surrounding context.
- The module is intentionally minimal and not suitable for structured tracing.
- Because `mcDebug_assert` aborts through `mcError_internalError`, using it for recoverable conditions would be inappropriate.

## Test/build signals

- A build with internal debugging enabled should show gated output only when the option is set.
- Negative tests that intentionally trip an assertion should verify that pending diagnostics flush before the internal error halt path.
- The no-op init/fini hooks indicate no initialization ordering constraints beyond normal module linkage.
