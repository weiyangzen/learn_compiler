# Research: sources/cmake/Source/cmMathCommand.cxx

## Purpose
Implements the `math()` CMake command, currently supporting the `EXPR` subcommand for integer expression evaluation and formatted output.

## Important APIs/data structures
- Main entry point: `cmMathCommand`.
- Internal helper: `HandleExprCommand`.
- Local enum `NumericFormat` selects decimal or hexadecimal rendering.
- Uses `cmExprParserHelper` to parse and evaluate expressions.

## Control flow
- `cmMathCommand` rejects empty input, dispatches only `EXPR`, and reports unknown subcommands.
- `HandleExprCommand` validates argument count, initializes the output variable to `"ERROR"`, parses optional `OUTPUT_FORMAT`, and defaults to decimal if unspecified.
- It invokes `cmExprParserHelper::ParseString`; on success it formats the resulting 64-bit integer with `snprintf`, emits any parser warning as an author diagnostic, and stores the final string in the makefile definition table.

## Dependencies
- Depends on `cmExprParserHelper`, `cmExecutionStatus`, `cmMakefile`, and `cmDiagnostics`.
- Uses KWIML integer format macros to keep 64-bit printing portable.

## Integration points
- Runs during CMake language evaluation and communicates results exclusively through a makefile variable definition.
- Warning delivery goes through the standard diagnostic channel rather than the message command.

## Risks
- The command assumes integer math semantics from `cmExprParserHelper`; any parser changes directly alter script behavior.
- The output variable is pessimistically set to `"ERROR"` before parsing, so partial failures may leave visible state behind by design.

## Test/build signals
- Coverage should include valid and invalid expressions, unknown options, missing option values, decimal and hexadecimal output, and warning-producing expressions.
- Portability signals include correct 64-bit formatting on all supported toolchains.
