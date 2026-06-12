# Research: sources/gcc/gcc/testsuite/gcc.dg/inline-23.c

## Purpose
This file is a GCC testsuite inlining regression case for `inline-23.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on preserving a narrow historical compiler behavior encoded through directives, generated dumps, and sometimes runtime checks. The visible code surface centers on __check_printsym_format, print_symbol, do_initcalls, s. Scenario shaping options include -std=gnu89.

## Important APIs/data structures
- Functions declared or defined in the testcase: __check_printsym_format, print_symbol, do_initcalls, s.
- Typedef aliases used to pin ABI or call signatures: my_intptr_t.
- GCC attributes under test: always_inline.

## Control flow
Execution and optimization pressure flow through __check_printsym_format, print_symbol, do_initcalls, s. Statement-level control flow is intentionally shallow.

## Dependencies
Direct header dependencies: <stddef.h>. Attribute parsing and propagation matter via always_inline. Compiler-pass dependencies are explicitly selected by options such as -std=gnu89. These inline-focused cases depend on the front end, middle end, and assembler output each preserving the expected inline emission semantics.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -std=gnu89. The path `sources/gcc/gcc/testsuite/gcc.dg/inline-23.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Attribute semantics are central, so parser or propagation refactors can invalidate the expectation. Inline cases are sensitive to language-mode semantics, emission rules, and target-specific code generation details.

## Test/build signals
Build/test signal summary: 21 source lines, 543 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), header coverage, attribute coverage, inline semantics coverage.
