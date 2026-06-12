# Research: sources/gcc/gcc/cobol/cdf.y

## Purpose
`cdf.y` is the Bison grammar for the COBOL Compiler Directives Facility and COPY syntax. It parses `>>DEFINE`, conditional compilation directives, `>>TURN` exception directives, call-convention directives, push/pop state directives, and `COPY ... REPLACING`.

## Important APIs/Data Structures
- `%union` carries booleans, numbers, strings, `cdf_arg_t`, `cdfval_base_t`, file pointers, and file sets through grammar actions.
- The global `copybook` object accumulates COPY source/library/replacement state.
- `exception_turn_t exception_turn` accumulates `>>TURN ... CHECKING` requests until `apply_cdf_turn`.
- `cdfval_add`, `cdfval_off`, `cdf_value`, `cdf_dictionary`, and the arithmetic/comparison operators implement the compile-time variable dictionary.
- `defined_cmd` injects `-D` command-line definitions into the same dictionary used by the grammar.

## Control Flow
The grammar starts at `top`, which accepts partial conditional directives, complete directives, or a `COPY` statement. `cdf_if`, `CDF_ELSE`, `CDF_END_IF`, `cdf_evaluate`, and related productions manipulate scanner parsing state so excluded regions are skipped. `cdf_define` mutates the dictionary and may create symbols for visible values. `cdf_turn` builds an `exception_turn_t` and commits it through `apply_cdf_turn`. `copybook_name` opens the copybook immediately, while `replace_by` records replacement operations that later scanner/input code consumes.

## Dependencies
This grammar depends on `cobol-system.h`, GCC tree/coretypes, frontend symbol support, `copybook.h`, `cbldiag.h`, `cdfval.h`, and exception declarations in `exceptg.h`. It also expects a Flex scanner (`yylex`/`ydflex`), location support, and many parser-state helpers defined elsewhere.

## Integration Points
It is the central control plane for frontend directives. Option handling in `cobol1.cc` seeds CDF variables and warning modes, copybook handling is delegated to `copybook.h`/`cdf-copy.cc`, and exception enablement is delegated to `except.cc` through `apply_cdf_turn`.

## Risks
The grammar performs substantial semantic work in actions, so parse errors can leave partially mutated global state. String ownership is manual in many reductions, scanner-parsing state must be pushed/popped correctly across nested conditionals, and numeric-vs-string expression handling is intentionally restricted, making incommensurate comparisons a recurring edge case.

## Test/Build Signals
Build signals include successful Bison generation and type compatibility with `cdfval_base_t`. Runtime signals include `yydebug` traces, dictionary diagnostics, COPY open failures, and parser error messages for malformed directives or unsupported expressions.
