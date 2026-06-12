# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-store-ccp-3.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets store CCP and store simplification. The main exercised entry points are f, and the harness uses `-O2` plus `-fdump-tree-optimized` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: Skipped on MIPS GNU/Linux target because __PIC__ can be defined for executables as well as shared libraries.

## Important APIs/Data Structures
- Function definitions: f.

## Control Flow
- `f` returns a value derived from the optimized path.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fno-common -fdump-tree-optimized.
- Target gating or extra harness conditions appear in: "" { .
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "conststaticvariable" 0 "optimized" { target { pie_enabled || nonpic } } } } */ and /* { dg-final { scan-tree-dump-times "conststaticvariable" 1 "optimized" { target { { ! pie_enabled } && { ! nonpic } } } } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- Target-specific gating means behavior may intentionally differ across architectures or ABI configurations.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-optimized.
- Key final assertions: { dg-final { scan-tree-dump-times "conststaticvariable" 0 "optimized" { target { pie_enabled || nonpic } } } } and { dg-final { scan-tree-dump-times "conststaticvariable" 1 "optimized" { target { { ! pie_enabled } && { ! nonpic } } } } }.
