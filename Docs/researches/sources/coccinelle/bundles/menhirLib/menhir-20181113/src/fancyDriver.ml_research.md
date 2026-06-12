# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/fancyDriver.ml

## Purpose
Provides the Menhir-specific parser driver that uses the incremental API plus generated state-to-message mappings to emit richer syntax errors than a basic monolithic parser would.

## Important APIs/Data Structures
- `fail buffer lexbuf : int -> 'a` looks up a parser-state message and reports a formatted syntax error.
- Overloaded `fail buffer lexbuf checkpoint` extracts the LR state from `HandlingError`.
- `grammar lexer lexbuf` is the parser entry point exposed to callers.

## Control Flow
`grammar` wraps the lexer with `MenhirLib.ErrorReports.wrap` to keep the last tokens, then invokes `loop_handle` from the incremental interpreter. On error, the checkpoint-based `fail` resolves the current state number, fetches a generated message from `ParserMessages.message` or falls back to a generic string, computes a token-window description with `ErrorReports.show`, trims the message newline, and aborts via `Error.error`.

## Dependencies
Depends on `Parser.MenhirInterpreter`, generated modules `Parser` and `ParserMessages`, `MenhirLib.ErrorReports`, `InputFile`, `Positions`, and `Error`.

## Integration Points
This is the runtime bridge between generated parser tables and user-facing error reporting. It expects the companion `ParserMessages` module to have been generated from a `.messages` file.

## Risks
The code assumes errors arrive only in `HandlingError` checkpoints and asserts otherwise. Message trimming assumes the generated message ends with a newline. If `ParserMessages` is incomplete, users fall back to a generic state-number message.

## Test/Build Signals
Successful integration requires generated parser and message modules to compile together. Runtime syntax-error tests are the meaningful signal for this module.
