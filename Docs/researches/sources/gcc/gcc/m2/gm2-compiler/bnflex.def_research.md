# Research: sources/gcc/gcc/m2/gm2-compiler/bnflex.def

## Purpose
`bnflex.def` declares a simple lexer for `pg`, likely the parser-generator grammar tooling used by GNU Modula-2. It handles character access, token advancement, reserved-word detection, and token pushback for a BNF-oriented input language.

## Important APIs/Data Structures
- Token enum: `TokenType` with identifiers, literals, code fragments, punctuation, grammar keywords, and EOF/error tokens.
- Source lifecycle: `OpenSource`, `CloseSource`.
- Character stream helpers: `GetChar`, `PutChar`, `SkipUntilWhite`, `SkipWhite`, `SkipUntilEoln`.
- Token inspection/advancement: `AdvanceToken`, `GetCurrentTokenType`, `GetCurrentToken`, `IsSym`, `SymIs`.
- Policy/control: `IsReserved`, `PushBackToken`, `SetDebugging`.
- Token payloads are `NameKey.Name` values.

## Control Flow
The file is interface-only. Expected caller flow is:
1. Open a grammar source file.
2. Repeatedly inspect or consume the current token with `IsSym`, `SymIs`, and `AdvanceToken`.
3. Use low-level character helpers for recovery or special scanning cases.
4. Optionally push back token/name state or enable debugging output.

## Dependencies
- Depends on `NameKey.Name` for token text identity.
- Semantically tied to parser-generator or grammar parsing code rather than the main Modula-2 front-end lexer.

## Integration Points
- Likely feeds a grammar parser that needs both token-level and character-level control.
- Pushback and whitespace-skipping helpers indicate integration with handwritten parsing logic.

## Risks
- Mixed token and raw-character APIs can create synchronization bugs if callers interleave them carelessly.
- Pushback by token `Name` rather than full token object suggests limited rollback fidelity.
- Debug toggles imply stateful global behavior rather than reentrant lexer instances.

## Test/Build Signals
- The enum gives a good map for lexer coverage tests.
- Regression tests should exercise reserved words, code-token handling, and pushback behavior.
- No local build or test scaffolding appears in the definition file.
