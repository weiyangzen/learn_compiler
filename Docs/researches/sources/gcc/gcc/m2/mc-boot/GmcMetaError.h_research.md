# Research: sources/gcc/gcc/m2/mc-boot/GmcMetaError.h

## Purpose
`GmcMetaError.h` declares the public C ABI for mc's template-driven diagnostic layer. It exposes the overload matrix used to report one or two formatted diagnostics with 1-4 operands, either against the current token, an explicit token, or a prebuilt dynamic string.

## Important APIs/Data Structures
- `mcMetaError_metaError1..4` and `mcMetaError_metaErrors1..4` use the current lexer token.
- `mcMetaError_metaErrorT1..4` and `mcMetaError_metaErrorsT1..4` accept an explicit token number.
- `mcMetaError_metaErrorString1..4` and `mcMetaError_metaErrorStringT1..4` accept `DynamicStrings_String` templates.
- The header depends on `DynamicStrings_String` from `GDynamicStrings.h`.

## Control Flow
This file contains declarations only. Runtime control starts in callers that choose one of the overload families, then transfers into `GmcMetaError.cc` for formatting, token selection, and diagnostic creation.

## Dependencies
The header brings in `config.h`, `system.h`, `GSYSTEM.h`, and `GDynamicStrings.h`, plus the common generated `PROC` compatibility typedefs.

## Integration Points
Any mc front-end component that wants high-level diagnostics includes this header instead of constructing `mcError` objects directly. The `extern "C"` wrappers also make the interface usable from generated C++ output without name mangling.

## Risks
The overload-heavy interface is type-light: operands are passed as raw byte arrays and lengths, so correctness depends on callers pairing each format template with the right argument shape. Because the header exposes many near-identical signatures, mismatched call sites are easy to introduce during generator or template changes.

## Test/Build Signals
The include guard and `EXTERN` pattern match the generated mc-boot convention. There are no tests or inline assertions here; correctness depends on successful linkage against `GmcMetaError.cc` and downstream diagnostic behavior.
