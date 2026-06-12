# Research: sources/gcc/gcc/testsuite/c-c++-common/Warray-bounds-10.c

## Purpose
This file is a GCC testsuite regression/coverage case tied to tree-optimization/99475 - bogus -Warray-bounds accessing an array. Its main purpose is to exercise array-bounds diagnostics under the exact source pattern encoded in the file. The harness requests `compile` mode, so the test succeeds or fails based on compilation diagnostics rather than runtime behavior.

## Important APIs/Data Structures
Defined functions: access_sa3, access_sa3_ptr, access_sa2_3_ptr, access_sa3_4_5_ptr, access_vla3, access_vla3_ptr, access_vla2_3_ptr, access_vla3_4_5_ptr. Referenced declarations/hooks: sink. Important data structures and compile-time helpers: structs: S, has.

## Control Flow
Compilation enters the test through 8 local function definition(s), with the harness inspecting diagnostics emitted from expressions/statements inside those functions. Visible control-flow markers in the source: if=2, do=1. The expected outcome is annotation-driven: 8 expected warning annotation(s), 18 no-warning/no-error guard annotation(s).

## Dependencies
Harness options: -O2 -Wall. External symbols/types assumed by the test: struct S sa3[3], struct S sa2_3[2][3], struct S sa3_4_5[3][4][5].

## Integration Points
The main integration point is the dejagnu annotation contract: `dg-do`, `dg-options`, and inline `dg-warning`/`dg-error`/`dg-bogus` markers tell the testsuite exactly which diagnostics must appear or must not appear.

## Risks
The primary risk is diagnostic drift: wording, location, or warning multiplicity can change when GCC front-end logic, folding, optimization, or pretty-printing changes. `dg-bogus` guards mean false positives are explicitly part of the regression surface, not just missing warnings. Several of these diagnostics depend on optimization or value-range reasoning, so false negatives can appear if folding/ranger behavior changes.

## Test/Build Signals
Build mode is `compile`. Key compiler switches: -O2 -Wall. 8 expected warning annotation(s), 18 no-warning/no-error guard annotation(s) The file prunes known noisy output with: empty struct has size 0 in C. Leading file comment signal: PR tree-optimization/99475 - bogus -Warray-bounds accessing an array.
