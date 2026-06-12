# Research: sources/cmake/Source/cmExprParserHelper.cxx

## Purpose
Provides the runtime support for CMake’s integer expression parser: scanner setup, parser invocation, diagnostic recording, and the arithmetic helpers used by grammar actions.

## Important APIs/Data Structures
- `ParseString` initializes the lexer/parser and captures the final numeric result.
- `LexInput` feeds characters from `InputBuffer` into the generated lexer.
- `Error`, `Warning`, `UnexpectedChar`, `SetResult`, and `SetError` manage parser diagnostics and result state.
- Arithmetic helpers `ShL`, `ShR`, `Add`, `Sub`, `Mul`, `Div`, `Mod`, and `Neg` implement semantics plus warnings/exceptions.
- Static `AddOverflow`, `SubOverflow`, and `MulOverflow` wrappers abstract compiler builtins.

## Control Flow
`ParseString` resets mutable state, creates a `yyscan_t`, installs `this` as lexer extra data, and invokes `cmExpr_yyparse`. Parser errors, runtime arithmetic failures, and range exceptions are normalized into user-facing error strings. Arithmetic helpers are designed for parser actions: some warn and continue with wrapped behavior (`ShL`, `ShR`, `Neg`, overflow-detected add/sub/mul`), while divide/modulo-by-zero throw exceptions that abort evaluation. Verbose mode prints the final expansion result to `stderr`.

## Dependencies
- Generated lexer interface from `cmExprLexer.h`.
- Generated parser entry `cmExpr_yyparse`.
- `cmStringAlgorithms` for error/warning formatting.
- Standard streams, exceptions, and integer types.

## Integration Points
The helper is the semantic backend for CMake expression parsing, likely used by higher-level commands that need arithmetic evaluation. The lexer receives it via `YY_EXTRA_TYPE`, and parser actions use its methods for all numeric operations and diagnostics.

## Risks
- On compilers without the overflow builtins, fallback helpers simply compute the expression and report no overflow, weakening diagnostics.
- Shift operations with negative or oversized exponents warn but mask the exponent and continue, which preserves execution at the cost of surprising semantics.
- Error state is stored in mutable strings; reusing one helper instance across parses requires the caller to rely on `ParseString`’s reset behavior.

## Test/Build Signals
Critical coverage areas are parse failures, overflow warnings, divide/modulo-by-zero exceptions, shift edge cases, and non-null verbose output behavior. Build correctness depends on the generated lexer/parser symbols and the compiler’s builtin support path.
