# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-prof/crossmodule-indir-call-topn-2.c

## Purpose
This file is a GCC testsuite profile-guided optimization regression for `crossmodule-indir-call-topn-2.c`. It relies on the default `gcc.dg` harness behavior plus any inline `dg-*` directives present in the file. It focuses on feedback-driven optimization decisions such as AFDO annotation, value profiling, indirect-call promotion, cloning, peeling, or block layout, usually validated through dump scans. The visible entrypoints or helper routines are one, two, foo, main. Scenario-shaping compiler options include -O2 -flto -DDOJOB=1 -fdump-ipa-profile_estimate.

## Important APIs/data structures
- Functions declared or defined in the file: one, two, foo, main.
- Macro fixtures or symbolic constants: MAXITER.
- File-scope objects or declaration anchors: two.

## Control flow
Execution pressure flows through one, two, foo, main. Visible statement structure includes 1 `for`, 1 `return`. `main` serves as the harness entrypoint that seeds inputs, invokes the reduced reproducer, and leaves result checking to direct comparisons or dump expectations.

## Dependencies
Direct header dependencies: <stdio.h>. Multi-file linkage is part of the testcase through additional sources crossmodule-indir-call-topn-1a.c. Target capability gating requires lto. Profile data availability is required through -fprofile-generate. Compiler configuration dependencies are selected with -O2 -flto -DDOJOB=1 -fdump-ipa-profile_estimate. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-options` contributes -O2 -flto -DDOJOB=1 -fdump-ipa-profile_estimate. `dg-additional-sources` contributes crossmodule-indir-call-topn-1a.c. `dg-require-profiling` contributes -fprofile-generate. `dg-require-effective-target` appears 1 time(s) to gate the target or validate the final artifact. `dg-final` appears 1 time(s) to gate the target or validate the final artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-prof/crossmodule-indir-call-topn-2.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
Target gating shows that architecture, ABI, runtime, or toolchain differences affect the expected result. Profile-driven cases are sensitive to profiling infrastructure, sample annotation availability, and dump naming conventions. The main risk is optimizer drift in feedback-directed decisions such as inlining, indirect-call promotion, value profiling, or cold/hot partitioning.

## Test/build signals
Build/test signal summary: 46 source lines, 778 bytes, 1 `dg-options` marker(s), 1 `dg-additional-sources` marker(s), 1 `dg-require-effective-target` marker(s), 1 `dg-require-profiling` marker(s), 1 `dg-final` marker(s), header/include coupling, multi-translation-unit coverage, profile-optimization coverage.
