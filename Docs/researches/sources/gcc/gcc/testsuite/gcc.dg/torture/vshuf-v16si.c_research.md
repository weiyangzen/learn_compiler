# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/vshuf-v16si.c

## Purpose
This file is a GCC testsuite vector shuffle regression for `vshuf-v16si.c`. DejaGnu treats it as a `run` testcase, with the contract encoded in inline `dg-*` directives. It focuses on `__builtin_shuffle` typing, mask interpretation, and vector lowering for one concrete lane count and element type. Scenario-shaping compiler options include -DEXPENSIVE" { target run_expensive_tests, -fno-common" { target hppa*-*-hpux*.

## Important APIs/data structures
- Macro fixtures or symbolic constants: UNSUPPORTED.
- Typedef aliases used to stabilize ABI, vector, or diagnostic signatures: VI.
- GCC attributes that materially shape the testcase: vector_size(64.

## Control flow
Visible statement structure includes 3 `if`.

## Dependencies
Direct header dependencies: "vshuf-16.inc", "vshuf-main.inc". Attribute parsing and propagation matter via vector_size(64. Compiler configuration dependencies are selected with -DEXPENSIVE" { target run_expensive_tests, -fno-common" { target hppa*-*-hpux*. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-do` contributes run. `dg-options` contributes -DEXPENSIVE" { target run_expensive_tests, -fno-common" { target hppa*-*-hpux*. `dg-skip-if` appears 2 time(s) to gate the target or validate the final artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/vshuf-v16si.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
Target gating shows that architecture, ABI, runtime, or toolchain differences affect the expected result. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is regression drift in the historical corner case that the reduced reproducer preserves.

## Test/build signals
Build/test signal summary: 18 source lines, 563 bytes, 1 `dg-do` marker(s), 2 `dg-options` marker(s), 2 `dg-skip-if` marker(s), header/include coupling, attribute coverage, vector shuffle coverage.
