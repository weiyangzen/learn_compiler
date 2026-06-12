# Research: sources/gcc/gcc/m2/mc-boot/GFormatStrings.h

## Purpose
`GFormatStrings.h` declares the public formatting API for the Modula-2 runtime’s lightweight string formatter.

## Important APIs/data structures
- Declares `FormatStrings_Sprintf0`, `FormatStrings_Sprintf1`, `FormatStrings_Sprintf2`, `FormatStrings_Sprintf3`, and `FormatStrings_Sprintf4`.
- Declares `FormatStrings_HandleEscape` for standalone backslash-escape expansion.
- Uses `DynamicStrings_String` from `GDynamicStrings.h` as the central string type; there are no public structs beyond that imported type.

## Control flow
- The header contains no executable flow, but the API shape implies a staged usage model: optional escape handling plus one-pass formatting with a fixed number of arguments.
- Separate `SprintfN` symbols avoid variadic dispatch and make generated call sites resolve to a known arity at compile time.

## Dependencies
- Includes `config.h`, `system.h`, `GSYSTEM.h`, and `GDynamicStrings.h`.
- Uses the `_FormatStrings_C` / `EXTERN` macro pattern for declaration-versus-definition control.

## Integration points
- Runtime modules needing formatted diagnostic strings or textual interpolation depend on this header instead of libc formatting.
- Because the interface is C-linkage-safe, generated C++ bootstrap code and C-facing runtime pieces can share the same symbols.

## Risks
- The API does not expose supported format-specifier constraints directly, so consumers must know the implementation contract from the module semantics.
- Fixed-arity formatting means callers needing more than four replacements must chain calls or use a different abstraction.

## Test/build signals
- The header is minimal and stable, which suggests most breakage would come from implementation drift in `GFormatStrings.cc` rather than interface churn.
- Presence of `DynamicStrings_String` in the signature is a signal that this module builds as part of the broader dynamic-strings runtime layer.
