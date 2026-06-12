# Research: sources/gcc/gcc/testsuite/gcc.dg/inline-22.c

## Purpose
This file is a GCC testsuite inlining regression case for `inline-22.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on preserving a narrow historical compiler behavior encoded through directives, generated dumps, and sometimes runtime checks. The visible code surface centers on f1, f2, f3. Scenario shaping options include -funit-at-a-time -Wno-attributes.

## Important APIs/data structures
- Functions declared or defined in the testcase: f1, f2, f3.
- GCC attributes under test: always_inline.

## Control flow
Execution and optimization pressure flow through f1, f2, f3. Statement-level control flow is intentionally shallow.

## Dependencies
Attribute parsing and propagation matter via always_inline. Compiler-pass dependencies are explicitly selected by options such as -funit-at-a-time -Wno-attributes. These inline-focused cases depend on the front end, middle end, and assembler output each preserving the expected inline emission semantics.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -funit-at-a-time -Wno-attributes. `dg-add-options` contributes bind_pic_locally. The path `sources/gcc/gcc/testsuite/gcc.dg/inline-22.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Attribute semantics are central, so parser or propagation refactors can invalidate the expectation. Inline cases are sensitive to language-mode semantics, emission rules, and target-specific code generation details.

## Test/build signals
Build/test signal summary: 8 source lines, 351 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-add-options` marker(s), attribute coverage, inline semantics coverage.
