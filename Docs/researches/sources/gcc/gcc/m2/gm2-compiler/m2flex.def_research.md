# Research: sources/gcc/gcc/m2/gm2-compiler/m2flex.def

## Purpose
`m2flex.def` is the Modula-2 declaration for the main GNU Modula-2 lexer implemented in C/flex. It exposes token retrieval plus precise source-position information suitable for diagnostics and GCC location tracking.

## Important APIs/Data Structures
- Source lifecycle: `OpenSource`, `CloseSource`.
- Token retrieval: `GetToken`.
- Source position: `GetLineNo`, `GetColumnNo`, `GetLocation`, `GetTotalLines`.
- Diagnostics: `M2Error`.
- Imported types: `SYSTEM.ADDRESS` for token payloads and `gcctypes.location_t` for GCC-compatible positions.

## Control Flow
The file is declarative, but the expected flow is clear:
1. Open a source file.
2. Repeatedly call `GetToken`, which both returns the current token and advances.
3. Query line, column, or GCC `location_t` when building diagnostics or AST/backend nodes.
4. Report lexer-positioned failures through `M2Error`.
5. Use `GetTotalLines` for summary or statistics.

## Dependencies
- Depends directly on GCC-style `location_t`.
- Serves parser, semantic analysis, and diagnostics layers that need consistent token positions.

## Integration Points
- Primary lexer contract for the Modula-2 front end.
- `GetLocation` is the key bridge to GCC diagnostic and tree-building code.
- Error-reporting and token retrieval are intentionally co-located to keep source context consistent.

## Risks
- Returning token payloads as `ADDRESS` weakens static typing across the interface.
- Position APIs must stay synchronized with `GetToken` advancement semantics or diagnostics will drift.
- Any mismatch with the underlying flex implementation would ripple into parser and GCC location handling.

## Test/Build Signals
- Important coverage areas are token advancement, line/column accuracy, and `location_t` consistency.
- The file itself is only an interface; practical validation is through parser and diagnostic regression tests.
