# Research: sources/gcc/gcc/m2/gm2-compiler/M2MetaError.def

## Purpose
`M2MetaError` exposes the compiler's high-level formatted error interface. It standardizes how later passes turn symbols, names, token positions, and message templates into user-facing diagnostics.

## Important APIs/data structures
The core API is a family of `MetaError*`, `MetaErrors*`, `MetaErrorT*`, and `MetaErrorString*` procedures, parameterized by arity and whether a token-localized diagnostic is required. `MetaErrorN*` variants accept `NameKey.Name`, `MetaString*` returns formatted strings without emitting a diagnostic, and `MetaErrorDecl` specializes declaration-related messages. The interface documents a substantial mini-format language with symbol, type, location, quoting, note/warning/error, color, dictionary, and chaining directives.

## Control flow
Callers first choose the right overload based on whether they have raw text, `DynamicStrings.String`, names, or a token number. The format string is then interpreted against one to four symbol operands, and optional directives can redirect the diagnostic locus, alter severity, or chain follow-on notes. `MetaString*` supports the same formatting path without committing to emission, which suggests a two-stage "format first, emit later" path for some clients.

## Dependencies
The definition imports `DynamicStrings.String` and `NameKey.Name`. Everything else is intentionally abstracted behind `CARDINAL` handles, implying coupling to the symbol table, token stream, and diagnostic back end without exposing them here.

## Integration points
This module is positioned as a shared service for parser passes, symbol builders, semantic checks, and declaration validation. The token-based overloads make it suitable for syntax/semantic diagnostics, while `MetaErrorDecl` connects directly to symbol classification logic.

## Risks
The format language is powerful but easy to misuse: wrong operand order, wrong token choice, or incorrect `%` directives can shift the locus or severity unexpectedly. The heavy use of `CARDINAL` symbol handles also means interface correctness depends on all callers agreeing on symbol identity and lifetime.

## Test/build signals
The definition file itself contains no tests, but it provides strong interface-level signals: overload coverage for 0-4 operands, explicit token-localized entry points, and detailed documentation of supported directives. A useful build signal is that many compiler passes can link against this interface without needing to duplicate formatting logic.
