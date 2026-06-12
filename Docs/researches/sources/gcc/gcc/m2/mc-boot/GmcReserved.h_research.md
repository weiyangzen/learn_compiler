# Research: sources/gcc/gcc/m2/mc-boot/GmcReserved.h

## Purpose
`GmcReserved.h` defines mc's token-kind enumeration for punctuation, reserved words, literals, identifiers, and comments. It is the canonical token ID list shared between lexer, parser, and any code that interprets token categories numerically.

## Important APIs/Data Structures
- `mcReserved_toktype` is a single large enum containing punctuation tokens first, then keyword tokens, then generic classes such as `identtok`, `realtok`, `stringtok`, and `commenttok`.
- No functions are declared; the header is purely a type definition.

## Control Flow
There is no executable logic here. Control flow happens in consumers that compare or switch over `mcReserved_toktype` values.

## Dependencies
The header only relies on the generated support includes and boolean compatibility definitions.

## Integration Points
The enum is a foundational contract for the lexer (`Gmcflex`) and any parser or semantic phase that consumes token streams. Stable ordering matters if other generated artifacts or serialized diagnostics depend on numeric token values.

## Risks
Because the enum is generated and positional, inserting or reordering members changes underlying numeric values across the compiler. The header also encodes one monolithic namespace, so downstream switch statements can become brittle as more reserved forms are added.

## Test/Build Signals
Build success depends on all token consumers sharing this exact definition. Useful validation comes from lexer/parser agreement and regression tests over token classification rather than from the header alone.
