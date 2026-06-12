# Research: sources/gcc/gcc/testsuite/gcc.dg/too-few-arguments.c

## Purpose
This file is a GCC testsuite case for `too-few-arguments.c` focused on front-end call diagnostic coverage. It is exercised through the `gcc.dg` DejaGnu harness using inline directives in the source. It locks in argument-count diagnostics for badly formed calls at the parser and semantic analysis layer. The visible callable surface centers on fn_a, fn_b, fn_c, fn_f, test_known_fn, test_callback.

## Important APIs/data structures
- Functions declared or defined in the file: fn_a, fn_b, fn_c, fn_f, test_known_fn, test_callback.
- `extern` contracts relied on by the testcase: fn_a, fn_b, fn_c, fn_f.
- Struct types exposed to parsing or optimization: foo.

## Control flow
Control enters through fn_a, fn_b, fn_c, fn_f, test_known_fn, test_callback when the testcase needs executable code. Statement-level control flow is intentionally shallow.

## Dependencies
The testcase expects external definitions or ABI contracts for fn_a, fn_b, fn_c, fn_f. Beyond those details, the source is mostly self-contained and relies on standard `gcc.dg` directive processing.

## Integration points
`dg-error` contributes too few arguments to function '\[^\n\r\]*'; expected 1, have 0, too few arguments to function '\[^\n\r\]*'; expected 2, have 1, too few arguments to function '\[^\n\r\]*'; expected at least 1, have 0, too few arguments to function 'f->callback_b'; expected 1, have 0, too few arguments to function 'f->callback_c'; expected 2, have 1. `dg-message` contributes declared here. The source path `sources/gcc/gcc/testsuite/gcc.dg/too-few-arguments.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or parser recovery changes can break the testcase without a real semantic regression. The general risk is regression drift in the narrow historical behavior the testcase was written to preserve.

## Test/build signals
Build/test signal summary: 28 source lines, 1027 bytes, 5 `dg-error` marker(s), 5 `dg-message` marker(s), front-end call diagnostic coverage.
