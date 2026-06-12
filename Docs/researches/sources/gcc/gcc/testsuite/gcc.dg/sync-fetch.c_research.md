# Research: sources/gcc/gcc/testsuite/gcc.dg/sync-fetch.c

## Purpose
This file is a GCC testsuite case for `sync-fetch.c` focused on legacy `__sync_*` atomic builtin handling. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. It validates the older GCC atomic builtin family, including typing, return-value semantics, and code-generation or diagnostic expectations. The visible callable surface centers on test_add_undeclared_first_arg, test_sub_undeclared_first_arg, test_or_undeclared_first_arg, test_and_undeclared_first_arg, test_xor_undeclared_first_arg, test_nand_undeclared_first_arg, test_add_undeclared_second_arg, test_sub_undeclared_second_arg, and 10 more.

## Important APIs/data structures
- Functions declared or defined in the file: test_add_undeclared_first_arg, test_sub_undeclared_first_arg, test_or_undeclared_first_arg, test_and_undeclared_first_arg, test_xor_undeclared_first_arg, test_nand_undeclared_first_arg, test_add_undeclared_second_arg, test_sub_undeclared_second_arg, test_or_undeclared_second_arg, test_and_undeclared_second_arg, test_xor_undeclared_second_arg, test_nand_undeclared_second_arg, and 6 more.

## Control flow
Control enters through test_add_undeclared_first_arg, test_sub_undeclared_first_arg, test_or_undeclared_first_arg, test_and_undeclared_first_arg, test_xor_undeclared_first_arg, test_nand_undeclared_first_arg, test_add_undeclared_second_arg, test_sub_undeclared_second_arg, and 10 more when the testcase needs executable code. Statement-level control flow is intentionally shallow.

## Dependencies
Beyond those details, the source is mostly self-contained and relies on standard `gcc.dg` directive processing.

## Integration points
`dg-do` contributes compile. `dg-error` contributes .b. undeclared, .a. undeclared, .m. undeclared. The source path `sources/gcc/gcc/testsuite/gcc.dg/sync-fetch.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or parser recovery changes can break the testcase without a real semantic regression. The general risk is regression drift in the narrow historical behavior the testcase was written to preserve.

## Test/build signals
Build/test signal summary: 115 source lines, 2715 bytes, 1 `dg-do` marker(s), 18 `dg-error` marker(s), legacy `__sync_*` atomic builtin handling.
