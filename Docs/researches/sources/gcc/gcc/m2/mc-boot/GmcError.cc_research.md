# Research: sources/gcc/gcc/m2/mc-boot/GmcError.cc

## Purpose

`GmcError.cc` implements the bootstrap compiler's buffered diagnostic system. It records fatal errors and warnings against token numbers, supports chained multi-location diagnostics, formats messages with Modula-2-aware name interpolation, reconstructs include stacks from lexical metadata, and decides when compilation must abort.

## Important APIs/data structures

- `struct mcError__T2_r`
  - One diagnostic node with `parent`, `child`, `next`, `fatal`, `s`, and `token`.
- Global state
  - `head` is the token-sorted root list of diagnostics.
  - `inInternal` prevents recursive fatal handling during internal errors.
- Public creation/format APIs
  - `mcError_internalError`
  - `mcError_writeFormat0/1/2/3`
  - `mcError_newError`, `mcError_newWarning`, `mcError_chainError`
  - `mcError_errorFormat0/1/2/3`, `mcError_errorString`, `mcError_errorStringAt`, `mcError_errorStringsAt2`
  - `mcError_warnFormat0/1`, `mcError_warnStringAt`, `mcError_warnStringsAt2`
  - `mcError_flushErrors`, `mcError_flushWarnings`, `mcError_errorAbort0`
- Internal helpers
  - `translateNameToCharStar`, `doFormat1/2/3`, `outString`, `checkIncludes`, `flushAll`.

## Control flow

1. Diagnostic creation
   - Errors/warnings are allocated with token positions and inserted into `head` in token order.
   - Chained secondary locations are stored through `child` links.
2. Message assembly
   - `doFormat1/2/3` allow `%a` placeholders to mean interned `nameKey_Name` values converted back to strings, while ordinary placeholders are passed through to `FormatStrings`.
3. Output
   - `flushWarnings` prints non-fatal diagnostics but does not halt.
   - `flushErrors` prints fatal diagnostics and then halts via `M2RTS_HALT`.
   - `flushAll` reconstructs include provenance using `mcLexBuf_findFileNameFromToken` and line/column lookups, then prints Xcode-style or GCC-style location leaders through `outString`.
4. Internal failures
   - `mcError_internalError` first flushes pending errors if not already inside internal-fatal handling, prints the internal compiler error banner, and halts.
5. Abort path
   - `mcError_errorAbort0` flushes warnings, optionally appends a final error, ensures at least one fatal diagnostic exists, and halts.

## Dependencies

- `GmcLexBuf.h`
  - Source file, line, column, token number, and include-stack reconstruction.
- `GDynamicStrings.h`, `GFormatStrings.h`, `GStrLib.h`, `GnameKey.h`
  - Message construction and `%a` name interpolation.
- `GStdIO.h`, `GFIO.h`, `GmcPrintf.h`
  - Character and formatted output.
- `GStorage.h`, `GM2RTS.h`
  - Allocation and fatal termination.
- `GASCII.h`
  - Output formatting helpers.

## Integration points

- `GmcComp.cc` flushes warnings and errors after each pass, making this module the pass gatekeeper.
- `GmcDebug.cc` routes assertion failures here.
- Generated parsers and semantic passes can create token-positioned diagnostics without knowing how include stacks or message formatting work.

## Risks

- The system is entirely token-number driven, so incorrect `mcLexBuf` state will misattribute diagnostics or produce bad include traces.
- Diagnostics are global and non-reentrant; concurrent compilations in one process would interfere.
- Fatal flushing destroys or nulls message state in non-debug mode, so repeated flushes must happen in the intended order.
- The implementation uses a mixed warning/error queue sorted only by token number, so caller expectations about original insertion order beyond token position may not hold.

## Test/build signals

- Multi-file include tests are important because `checkIncludes` reconstructs nested include provenance.
- Diagnostics tests should cover `%a` formatting, chained secondary locations, warnings-only passes, and fatal halting.
- The presence of Xcode-style output formatting shows IDE-oriented consumers may depend on exact location syntax.
