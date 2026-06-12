# Research: sources/gcc/gcc/cobol/cbldiag.h

## Purpose
`cbldiag.h` defines the public diagnostic interface for the GCC COBOL frontend. It standardizes location types, diagnostic IDs, user-facing message entry points, unimplemented-feature reporting, and optional debug tracing around source locations.

## Important APIs/Data Structures
- `YYLTYPE` and `YDFLTYPE` mirror parser/scanner location records.
- `cbl_loc_t` is a COBOL-friendly wrapper that converts to and from `YYLTYPE`.
- `enum cbl_diag_id_t` enumerates frontend-specific warning/error categories such as copybook, lexical, dialect, parser, and syntax diagnostics.
- Diagnostic entry points include `yyerror`, `cbl_message`, `error_msg`, `warn_msg`, `error_msg_direct`, `yyerrorvl`, `cbl_unimplemented*`, and `dbgmsg`.
- `location_dump` is a debug-only template helper keyed off `yy_flex_debug` and `update_location`.

## Control Flow
Normal frontend code calls the diagnostic wrappers with either explicit locations or implicit parser state. Debug location dumping is conditional on scanner debug flags and environment variables. The header itself does not choose severity; it exposes the APIs used by the parser, lexer, and semantic routines to do so consistently.

## Dependencies
The file assumes GCC-style diagnostic format attributes via `ATTRIBUTE_GCOBOL_DIAG`, runtime access to `getenv`, and shared frontend globals such as `yy_flex_debug`. It also depends on `cobol-system.h` having established the right GCC/system include environment.

## Integration Points
This header is included across the COBOL frontend: parser actions, copybook handling, exception processing, and option handling all emit diagnostics through these declarations. The `cbl_diag_id_t` values also line up with warning-option plumbing in `cobol1.cc`.

## Risks
The header mixes parser-generated location conventions with custom wrappers, so mismatched typedefs or duplicate generated definitions are a risk. It also exposes many variadic functions, meaning format/argument mismatches are possible despite GCC attributes. Debug behavior depends on environment variables and global debug flags, which can make location issues hard to reproduce.

## Test/Build Signals
Compile-time format checking from `ATTRIBUTE_GCOBOL_DIAG` is a major safeguard. Runtime signals come from parser/lexer diagnostics, optional `dbgmsg` output, and location dumps triggered by `-fflex-debug`, `-fyacc-debug`, or `update_location`.
