# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-prof/afdo-lto_priv-header-0.c

## Purpose
This file is a GCC testsuite profile-guided optimization regression for `afdo-lto_priv-header-0.c`. It relies on the default `gcc.dg` harness behavior plus any inline `dg-*` directives present in the file. It focuses on feedback-driven optimization decisions such as AFDO annotation, value profiling, indirect-call promotion, cloning, peeling, or block layout, usually validated through dump scans. The visible entrypoints or helper routines are global, main. Scenario-shaping compiler options include -O2 -flto -fdump-ipa-afdo.

## Important APIs/data structures
- Functions declared or defined in the file: global, main.
- `extern` contracts relied on from the harness, libc, or companion translation units: global.
- Macro fixtures or symbolic constants: TRIP.
- GCC attributes that materially shape the testcase: noinline, noipa.

## Control flow
Execution pressure flows through global, main. Visible statement structure includes 2 `if`, 6 `for`, 1 `return`. `main` serves as the harness entrypoint that seeds inputs, invokes the reduced reproducer, and leaves result checking to direct comparisons or dump expectations. Post-compile validation also inspects emitted artifacts with patterns such as No afdo profile for main, No afdo profile for use, No afdo profile for foo, No afdo profile for effect_2, and 1 more.

## Dependencies
Direct header dependencies: "afdo-lto_priv-header-0.h". Attribute parsing and propagation matter via noinline, noipa. The file expects companion definitions from the harness, runtime, or libc for global. Multi-file linkage is part of the testcase through additional sources afdo-lto_priv-header-1.c. Target capability gating requires lto. Profile data availability is required through -fauto-profile. Compiler configuration dependencies are selected with -O2 -flto -fdump-ipa-afdo. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-options` contributes -O2 -flto -fdump-ipa-afdo. `dg-additional-sources` contributes afdo-lto_priv-header-1.c. `dg-require-profiling` contributes -fauto-profile. `dg-require-effective-target` appears 1 time(s) to gate the target or validate the final artifact. `dg-final` appears 5 time(s) to gate the target or validate the final artifact. Artifact checks scan for patterns such as No afdo profile for main, No afdo profile for use, No afdo profile for foo, No afdo profile for effect_2, and 1 more. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-prof/afdo-lto_priv-header-0.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
Target gating shows that architecture, ABI, runtime, or toolchain differences affect the expected result. Profile-driven cases are sensitive to profiling infrastructure, sample annotation availability, and dump naming conventions. Any scan over tree, IPA, RTL, or assembler dumps is brittle against pass renaming and harmless formatting churn. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is optimizer drift in feedback-directed decisions such as inlining, indirect-call promotion, value profiling, or cold/hot partitioning.

## Test/build signals
Build/test signal summary: 47 source lines, 1326 bytes, 1 `dg-options` marker(s), 1 `dg-additional-sources` marker(s), 1 `dg-require-effective-target` marker(s), 1 `dg-require-profiling` marker(s), 5 `dg-final` marker(s), header/include coupling, attribute coverage, multi-translation-unit coverage, artifact scan coverage, profile-optimization coverage.
