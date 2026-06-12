# Research: sources/gcc/gcc/testsuite/gcc.dg/inline6.c

## Purpose
This file is a GCC testsuite inlining regression case for `inline6.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on preserving a narrow historical compiler behavior encoded through directives, generated dumps, and sometimes runtime checks. The visible code surface centers on func1, func2, func3. Scenario shaping options include -std=gnu89.

## Important APIs/data structures
- Functions declared or defined in the testcase: func1, func2, func3.
- `extern` contracts depended on by the testcase: j, func1, func2.
- File-scope objects or declaration anchors: i, j.

## Control flow
Execution and optimization pressure flow through func1, func2, func3. Visible statement structure includes 3 `return`.

## Dependencies
The testcase assumes definitions from the harness or companion objects for j, func1, func2. Compiler-pass dependencies are explicitly selected by options such as -std=gnu89. These inline-focused cases depend on the front end, middle end, and assembler output each preserving the expected inline emission semantics.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -std=gnu89. `dg-warning` contributes static. The path `sources/gcc/gcc/testsuite/gcc.dg/inline6.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
The contract depends on exact diagnostics or optimization remarks, so wording and site changes can break the testcase without changing user-visible semantics. Inline cases are sensitive to language-mode semantics, emission rules, and target-specific code generation details.

## Test/build signals
Build/test signal summary: 14 source lines, 258 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-warning` marker(s), inline semantics coverage.
