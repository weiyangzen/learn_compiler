# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/vec-cvt-1.c

## Purpose
This file is a GCC testsuite vector-lowering regression for `vec-cvt-1.c`. It is driven by DejaGnu as a `run` testcase with the compiler contract encoded in inline `dg-*` directives. Top-of-file notes capture intent such as This test is too big for small targets.. It focuses on vector type lowering, builtin shuffle semantics, or permutation canonicalization that previously triggered wrong-code or ICE regressions. The visible entrypoints or helper routines are FLTTEST.

## Important APIs/data structures
- Functions declared or defined in the file: FLTTEST.
- Macro fixtures or symbolic constants: N, FN1, FN, FLTTEST.
- File-scope objects or declaration anchors: N.
- GCC attributes that materially shape the testcase: noinline, noclone.
- Inline assembly operands are used to pin register constraints or force the compiler to materialize a specific operand form.

## Control flow
Execution pressure flows through FLTTEST. Visible statement structure includes 26 `if`, 18 `for`, 1 `return`. Failure paths generally terminate through `abort`, so any wrong-code manifestation becomes an immediate runtime crash in `dg-do run` mode.

## Dependencies
Direct header dependencies: <stdlib.h>. Attribute parsing and propagation matter via noinline, noclone. Target capability gating requires size32plus. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg/torture` harness plus the passes exercised by the source pattern.

## Integration points
`dg-do` contributes run. `dg-require-effective-target` appears 1 time(s) to gate the target or validate the final artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/vec-cvt-1.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
Target gating indicates architecture, runtime, or ABI sensitivity. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. Inline assembly constraints tightly couple the file to GCC operand classification and register allocation decisions. The main risk is regression drift in the exact historical corner case the reduced reproducer was written to preserve.

## Test/build signals
Build/test signal summary: 213 source lines, 5657 bytes, 1 `dg-do` marker(s), 1 `dg-require-effective-target` marker(s), header/include coupling, attribute coverage.
