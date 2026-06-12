# Research: sources/gcc/gcc/cobol/cdfval.h

## Purpose
`cdfval.h` defines the value representation used by the COBOL directive parser for compile-time variables and expressions. It exists primarily to satisfy Bison's semantic-value constraints while still carrying enough metadata for diagnostics and dictionary storage.

## Important APIs/Data Structures
- `cdfval_base_t` is a POD base carrying `off`, `string`, and `number`, plus `operator()(const YDFLTYPE&)` for integer validation in parser actions.
- `cdfval_t` extends the base with `lineno` and `filename`, capturing definition provenance for diagnostics.
- `cdf_arg_t` pairs a token kind with string payload for COPY replacement parsing.
- `cdf_value(const char[])`, `cdf_value(const char[], const cdfval_t&)`, and `cdf_dictionary()` expose the variable dictionary API.
- `is_numeric()` and `as_number()` provide lightweight type inspection.

## Control Flow
There is almost no control flow in the header. Constructors capture the current `yylineno` and `cobol_filename()` at definition time, and parser actions later use the base/value types to carry constants, strings, and `OFF` state through grammar reductions.

## Dependencies
The file depends on parser global state (`yylineno`), filename tracking, `REAL_VALUE_TYPE` conversion support, and standard C++ containers for the dictionary typedef. It also assumes scanner state via `scanner_parsing()`.

## Integration Points
`cdf.y` uses `cdfval_base_t` in its `%union` and converts to `cdfval_t` when storing values in the dictionary or reporting previous definitions. Command-line `-D` processing also populates the same dictionary type.

## Risks
String ownership is external; the struct stores raw `const char *` pointers rather than owning strings. The design also relies on global parser state for file and line provenance, so values created outside expected parse contexts may get misleading metadata.

## Test/Build Signals
The strongest build signal is that Bison semantic-value generation succeeds with the POD base type. Runtime signals include accurate redefinition diagnostics, correct numeric-vs-string behavior in CDF expressions, and assertion failures if `as_number()` is misused on non-numeric values.
