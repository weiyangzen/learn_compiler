# Research: sources/gcc/gcc/testsuite/gcc.dg/cr-decimal-dig-2.c

## Purpose
This file is a GCC `gcc.dg` testcase for decimal floating literal lexical handling around carriage-return/newline sequences. The primary harness mode is `compile`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `Test TS 18661-1 CR_DECIMAL_DIG: not in C23 without __STDC_WANT_IEC_60559_BFP_EXT__ defined.`. The testcase is mostly declaration- or macro-driven, so the important behavior happens before ordinary runtime control flow exists. DejaGnu metadata narrows the contract with dg-do: compile, dg-options: -std=c23.

## Important APIs/Data Structures
- The file intentionally minimizes API surface; the relevant structure is the single malformed construct, directive, or header context being presented to GCC.

## Control Flow
Control flow is intentionally minimal because the testcase is driven by preprocessing, declaration parsing, or expected diagnostics. The source is effectively straight-line, which matches a reduced compiler reproducer more than an application routine. For non-run harness modes, the compiler phase outcome matters more than runtime branching.

## Dependencies
- Header dependencies: <float.h>.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: compile, dg-options: -std=c23.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/cr-decimal-dig-2.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
The dominant risk is regression drift in a narrow compiler corner case: these files are reduced or synthetic probes whose oracle can move after small compiler changes.

## Test/Build Signals
Build/test signal summary: 10 source lines, 240 bytes, 2 directive categories, harness mode `compile`.
