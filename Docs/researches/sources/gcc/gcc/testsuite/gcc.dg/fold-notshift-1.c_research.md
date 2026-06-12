# Research: sources/gcc/gcc/testsuite/gcc.dg/fold-notshift-1.c

## Purpose
This GCC `gcc.dg` fold regression exercises bitwise-not shift identities through tiny functions that should collapse to a simpler form during optimization. It exists to pin down specific tree-folding and late cleanup behavior in `fold-notshift-1.c` rather than to model application logic. PR tree-optimization/54579.

## Important APIs/Data Structures
Primary local entry points: `asr1`, `asr1l`, `asr_conv`, `asr_conv2`, `asr_conv3`, `asr_conv4`, `asr_conv5`, `asr2`, `asr3`, `asr3l`, and 1 more. Important types or aliases: `int32_t`, `int64_t`.

## Control Flow
Control flow is almost entirely a set of tiny expression wrappers such as `asr1`, `asr1l`, `asr_conv`, `asr_conv2`, `asr_conv3`, `asr_conv4`, `asr_conv5`, `asr2`, and 3 more. The important path is the compiler pipeline: parse the expression shape, optimize under the requested pass/options, and then verify via dump or assembler scans that the unfused operators disappeared or the replacement builtin/pattern remained.

## Dependencies
The file depends on the GCC DejaGnu testsuite harness to honor inline `dg-*` directives. Important build flags: `"-O -fdump-tree-cddce1"`. Post-compile validation depends on dump, assembler, or HTML-runner directives staying compatible with GCC's emitted artifacts.

## Integration Points
The test integrates front-end parsing with middle-end simplification passes through `dg-options`-selected dumps and negative scan assertions. Many of these files are specifically guarding the handoff between generic tree folding, reassociation, and later cleanup passes such as CDDCE or optimized-tree emission.

## Risks
Scan-based checks are brittle against legitimate refactors in dump formatting, builtin naming, or assembly spelling. Optimizer regressions can be silent if a transform merely becomes less canonical rather than wrong, so these tiny files need to stay narrowly targeted.

## Test/Build Signals
`dg-do` requests `compile`. Post-compile validation adds 2 `dg-final` scans or runners. Build configuration of interest: `"-O -fdump-tree-cddce1"`.
