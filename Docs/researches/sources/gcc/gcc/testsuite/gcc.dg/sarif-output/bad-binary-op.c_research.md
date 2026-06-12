# Research: sources/gcc/gcc/testsuite/gcc.dg/sarif-output/bad-binary-op.c

## Purpose
This file is a GCC testsuite C testcase for `bad-binary-op.c`. It is consumed by the GCC testsuite harness as a companion source artifact, helper header, or validator script rather than as a standalone binary. It drives a diagnostic scenario whose output is consumed as SARIF, so source spelling, include chains, and caret locations must remain stable enough for structured report validation. The visible callable surface centers on callee_4a, callee_4b, test_4. Scenario-shaping options include -fdiagnostics-show-caret -fdiagnostics-add-output=sarif.

## Important APIs/data structures
- Functions declared or defined here: callee_4a, callee_4b, test_4.
- `extern` contracts or harness hooks: callee_4a, callee_4b.
- Struct types visible to parsing, layout, debug-info, or optimization checks: s, t.
- Typedef aliases used to pin front-end or ABI interpretation: S, T.
- File-scope objects and declaration anchors: s, t.

## Control flow
Execution and compiler pressure flow through callee_4a, callee_4b, test_4. Visible statement structure includes 2 `return`.

## Dependencies
The testcase expects harness or libc-provided definitions for callee_4a, callee_4b. Compiler-pass dependencies are selected with options such as -fdiagnostics-show-caret -fdiagnostics-add-output=sarif. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-options` contributes -fdiagnostics-show-caret -fdiagnostics-add-output=sarif. `dg-error` contributes invalid operands to binary \+. `dg-final` appears 2 time(s) to gate execution or validate the final compiler artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/sarif-output/bad-binary-op.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or the chosen emission point can break the testcase without a semantic regression. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 30 source lines, 842 bytes, 1 `dg-options` marker(s), 1 `dg-error` marker(s), 2 `dg-final` marker(s).
