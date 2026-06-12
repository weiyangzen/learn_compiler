# Research: sources/gcc/gcc/m2/gm2-compiler/CLexBuf.def

## Purpose
This definition module exposes the token buffer used by the C lexer path (`clex`). It combines token-stream buffering with simple macro-definition management and source-location lookup.

## Important APIs/Data Structures
The central data structure is the public `toktype` enumeration, which covers punctuation, numeric literals, strings, C keywords, and preprocessor tokens. Public mutable state is exposed through `currenttoken`, `currentstring`, and `currentinteger`. The API splits into macro controls (`EnableMacroSubstitutions`, `IsMacroDefined`, `NoArgs`, `DefineMacro`, `UnDefineMacro`), source lifecycle (`OpenSource`, `CloseSource`, `ReInitialize`, `ResetForNewPass`), token consumption (`GetToken`, `InsertToken`, `InsertTokenAndRewind`), location lookup (`GetLineNo`, `GetTokenNo`, `TokenToLineNo`, `FindFileNameFromToken`, `GetFileName`), and producer hooks (`AddTok*`, `SetFile`, `PushFile`, `PopFile`, `FlushTokens`).

## Control Flow
A normal caller opens a source, enables or disables macro substitution, lets the lexer feed tokens through `AddTok*`, and consumes them with `GetToken`. The buffer can be rewound between passes with `ResetForNewPass`, or reinitialized completely with `ReInitialize`. Include transitions are tracked explicitly with `SetFile`, `PushFile`, and `PopFile`.

## Dependencies
It imports raw pointers through `SYSTEM.ADDRESS`, string values via `DynamicStrings.String`, and macro names via `NameKey.Name`.

## Integration Points
This interface sits between the low-level C lexer producer and higher parsing or preprocessing logic. Its token-number-to-line/file services are also an integration point for diagnostics tied to buffered tokens.

## Risks
The interface is highly stateful and exposes globals directly, so callers must respect sequencing. Macro substitution, inserted tokens, and file-depth tracking can easily desynchronize line or token numbers if producer and consumer code disagree on ordering.

## Test/Build Signals
Build success depends on exact agreement between the lexer implementation and this exported token enum and producer API. Useful validation signals are stable token numbering across passes, correct file/line recovery for included files, and correct behavior when tokens are inserted and rewound.
