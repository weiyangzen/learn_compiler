# Research: sources/gcc/gcc/m2/gm2-compiler/M2Reserved.def

## Purpose
`M2Reserved` defines the compiler's reserved-word and token vocabulary. It maps interned names to token kinds and publishes canonical `Name` values for punctuation, keywords, and several GNU Modula-2 extensions.

## Important APIs/data structures
The central data structure is `toktype`, an enum covering punctuation, keywords, directive markers, literals, identifiers, and extension tokens such as `AsmTok`, `AttributeTok`, `BuiltinTok`, and `InlineTok`. The module also exports module-global `Name` variables for each canonical token spelling plus `IsReserved` and `tokToTok`.

## Control flow
The likely flow is: the lexer interns text with `NameKey`, asks `IsReserved` whether a `Name` maps to a reserved token, and if true receives the corresponding `toktype`. The reverse mapping through `tokToTok` supports diagnostics, pretty-printing, or token regeneration.

## Dependencies
The only explicit dependency is `NameKey.Name`. The module is otherwise foundational: many front-end stages depend on this token catalog, but it depends on little beyond name interning.

## Integration points
Primary consumers are the lexer, parser, diagnostics, and any code that needs canonical keyword names. The exported `Name` globals also let other modules compare against reserved words without re-interning strings.

## Risks
This is a central language-definition boundary. Any mismatch between enum ordering, canonical names, and lexer/parser expectations would ripple across the entire front end. Extension tokens increase the need to keep dialect and keyword policy synchronized.

## Test/build signals
The file gives strong static signals: a complete token enum, paired canonical `Name` exports, and forward/reverse lookup functions. Useful tests include keyword recognition, punctuation tokenization, and round-tripping `toktype` through `tokToTok`.
