# Research: sources/gcc/gcc/m2/gm2-compiler/cflex.def

## Purpose
`cflex.def` exposes a Modula-2-facing interface to a C lexer. It is designed for lexing C source or headers, including preprocessing-sensitive parsing control and typedef tracking.

## Important APIs/Data Structures
- Source lifecycle: `OpenSource`, `CloseSource`.
- Token stream: `GetToken`, `AdvanceToken`, `GetLineNo`.
- Diagnostics/control: `CError`, `ParsingOn`, `SetSearchPath`, `AddTypeDef`.
- Tokens are returned as raw `ADDRESS`, which implies string or lexer-owned token payloads rather than structured token records.

## Control Flow
The API suggests this usage pattern:
1. Set search path and known typedef names as needed.
2. Open a C source input.
3. Consume tokens via `GetToken` and `AdvanceToken`.
4. Toggle `ParsingOn(FALSE)` to skip non-active regions except preprocessor condition delimiters.
5. Report syntax or lexical issues with `CError`.

## Dependencies
- Imports only `SYSTEM.ADDRESS`, but comments show hidden dependence on a lexer, preprocessor-line handling, and typedef symbol accumulation.

## Integration Points
- Suitable for C wrapper/header parsing in the Modula-2 toolchain.
- `SetSearchPath` and `AddTypeDef` indicate cooperation with preprocessing and semantic type discovery.

## Risks
- Raw `ADDRESS` tokens make type safety weak across the language boundary.
- `ParsingOn` encodes preprocessor-state policy inside the lexer API, which can be brittle if callers misunderstand skipped regions.
- Typedef tracking must stay synchronized with actual declarations to avoid token misclassification.

## Test/Build Signals
- High-value tests would cover preprocessor conditional skipping, typedef-sensitive lexing, and line-number reporting.
- Build verification is primarily interface compatibility between the lexer implementation and Modula-2 callers.
