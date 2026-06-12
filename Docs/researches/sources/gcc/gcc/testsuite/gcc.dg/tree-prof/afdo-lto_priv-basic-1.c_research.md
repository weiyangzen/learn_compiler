# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-prof/afdo-lto_priv-basic-1.c

## Purpose
This file is a GCC testsuite profile-guided optimization regression for `afdo-lto_priv-basic-1.c`. It relies on the default `gcc.dg` harness behavior plus any inline `dg-*` directives present in the file. It focuses on feedback-driven optimization decisions such as AFDO annotation, value profiling, indirect-call promotion, cloning, peeling, or block layout, usually validated through dump scans. The visible entrypoints or helper routines are do_nothing, effect_1, effect_2, global. Scenario-shaping compiler options include -O2 -flto -fdump-ipa-afdo.

## Important APIs/data structures
- Functions declared or defined in the file: do_nothing, effect_1, effect_2, global.
- GCC attributes that materially shape the testcase: noinline, noipa.

## Control flow
Execution pressure flows through do_nothing, effect_1, effect_2, global. Visible statement structure includes 4 `for`. Post-compile validation also inspects emitted artifacts with patterns such as No afdo profile for global, No afdo profile for effect_2, No afdo profile for effect_1, No afdo profile for do_nothing.

## Dependencies
Attribute parsing and propagation matter via noinline, noipa. Multi-file linkage is part of the testcase through additional sources afdo-lto_priv-basic-0.c. Target capability gating requires lto. Profile data availability is required through -fauto-profile. Compiler configuration dependencies are selected with -O2 -flto -fdump-ipa-afdo. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-options` contributes -O2 -flto -fdump-ipa-afdo. `dg-additional-sources` contributes afdo-lto_priv-basic-0.c. `dg-require-profiling` contributes -fauto-profile. `dg-require-effective-target` appears 1 time(s) to gate the target or validate the final artifact. `dg-final` appears 4 time(s) to gate the target or validate the final artifact. Artifact checks scan for patterns such as No afdo profile for global, No afdo profile for effect_2, No afdo profile for effect_1, No afdo profile for do_nothing. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-prof/afdo-lto_priv-basic-1.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
Target gating shows that architecture, ABI, runtime, or toolchain differences affect the expected result. Profile-driven cases are sensitive to profiling infrastructure, sample annotation availability, and dump naming conventions. Any scan over tree, IPA, RTL, or assembler dumps is brittle against pass renaming and harmless formatting churn. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is optimizer drift in feedback-directed decisions such as inlining, indirect-call promotion, value profiling, or cold/hot partitioning.

## Test/build signals
Build/test signal summary: 20 source lines, 862 bytes, 1 `dg-options` marker(s), 1 `dg-additional-sources` marker(s), 1 `dg-require-effective-target` marker(s), 1 `dg-require-profiling` marker(s), 4 `dg-final` marker(s), attribute coverage, multi-translation-unit coverage, artifact scan coverage, profile-optimization coverage.
