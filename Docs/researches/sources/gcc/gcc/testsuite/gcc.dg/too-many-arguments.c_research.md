# Research: sources/gcc/gcc/testsuite/gcc.dg/too-many-arguments.c

## Purpose
This file is a GCC testsuite case for `too-many-arguments.c` focused on front-end call diagnostic coverage. It is exercised through the `gcc.dg` DejaGnu harness using inline directives in the source. It locks in argument-count diagnostics for badly formed calls at the parser and semantic analysis layer. The visible callable surface centers on fn_a, fn_b, fn_c, test_known_fn, test_callback. Compilation is shaped by options such as -std=c23, -fdiagnostics-show-caret.

## Important APIs/data structures
- Functions declared or defined in the file: fn_a, fn_b, fn_c, test_known_fn, test_callback.
- `extern` contracts relied on by the testcase: fn_a, fn_b, fn_c.
- Struct types exposed to parsing or optimization: foo.

## Control flow
Control enters through fn_a, fn_b, fn_c, test_known_fn, test_callback when the testcase needs executable code. Statement-level control flow is intentionally shallow.

## Dependencies
The testcase expects external definitions or ABI contracts for fn_a, fn_b, fn_c. Compiler pipeline dependencies are selected with options such as -std=c23, -fdiagnostics-show-caret. Beyond those details, the source is mostly self-contained and relies on standard `gcc.dg` directive processing.

## Integration points
`dg-additional-options` contributes -std=c23, -fdiagnostics-show-caret. `dg-error` contributes too many arguments to function 'fn_a'; expected 0, have 1, too many arguments to function 'fn_b'; expected 0, have 1, too many arguments to function 'fn_c'; expected 1, have 2, too many arguments to function 'f->callback_a'; expected 0, have 1, too many arguments to function 'f->callback_b'; expected 0, have 1, and 1 more. `dg-message` contributes declared here. The source path `sources/gcc/gcc/testsuite/gcc.dg/too-many-arguments.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or parser recovery changes can break the testcase without a real semantic regression. The general risk is regression drift in the narrow historical behavior the testcase was written to preserve.

## Test/build signals
Build/test signal summary: 83 source lines, 2776 bytes, 2 `dg-additional-options` marker(s), 6 `dg-error` marker(s), 6 `dg-message` marker(s), front-end call diagnostic coverage.
