# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-prof/afdo-crossmodule-1.c

## Purpose
This file is a GCC testsuite profile-guided optimization regression for `afdo-crossmodule-1.c`. It relies on the default `gcc.dg` harness behavior plus any inline `dg-*` directives present in the file. It focuses on feedback-driven optimization decisions such as AFDO annotation, value profiling, indirect-call promotion, cloning, peeling, or block layout, usually validated through dump scans. The visible entrypoints or helper routines are foo2, foo, bar, main. Scenario-shaping compiler options include -O3 -flto -fdump-ipa-afdo_offline -fdump-tree-einline-details.

## Important APIs/data structures
- Functions declared or defined in the file: foo2, foo, bar, main.
- `extern` contracts relied on from the harness, libc, or companion translation units: bar.
- File-scope objects or declaration anchors: c.

## Control flow
Execution pressure flows through foo2, foo, bar, main. Visible statement structure includes 1 `for`, 3 `return`. `main` serves as the harness entrypoint that seeds inputs, invokes the reduced reproducer, and leaves result checking to direct comparisons or dump expectations. Post-compile validation also inspects emitted artifacts with patterns such as Indirect call -> speculative call foo.. => foo2, Removing external inline: main:5 bar, Offlining function inlined to other module: bar:2 foo.

## Dependencies
The file expects companion definitions from the harness, runtime, or libc for bar. Multi-file linkage is part of the testcase through additional sources afdo-crossmodule-1b.c. Target capability gating requires lto. Profile data availability is required through -fauto-profile. Compiler configuration dependencies are selected with -O3 -flto -fdump-ipa-afdo_offline -fdump-tree-einline-details. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-options` contributes -O3 -flto -fdump-ipa-afdo_offline -fdump-tree-einline-details. `dg-additional-sources` contributes afdo-crossmodule-1b.c. `dg-require-profiling` contributes -fauto-profile. `dg-require-effective-target` appears 1 time(s) to gate the target or validate the final artifact. `dg-final` appears 3 time(s) to gate the target or validate the final artifact. Artifact checks scan for patterns such as Indirect call -> speculative call foo.. => foo2, Removing external inline: main:5 bar, Offlining function inlined to other module: bar:2 foo. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-prof/afdo-crossmodule-1.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
Target gating shows that architecture, ABI, runtime, or toolchain differences affect the expected result. Profile-driven cases are sensitive to profiling infrastructure, sample annotation availability, and dump naming conventions. Any scan over tree, IPA, RTL, or assembler dumps is brittle against pass renaming and harmless formatting churn. The main risk is optimizer drift in feedback-directed decisions such as inlining, indirect-call promotion, value profiling, or cold/hot partitioning.

## Test/build signals
Build/test signal summary: 29 source lines, 821 bytes, 1 `dg-options` marker(s), 1 `dg-additional-sources` marker(s), 1 `dg-require-effective-target` marker(s), 1 `dg-require-profiling` marker(s), 3 `dg-final` marker(s), multi-translation-unit coverage, artifact scan coverage, profile-optimization coverage.
