# Research: sources/gcc/gcc/testsuite/c-c++-common/Wduplicated-branches-8.c

## Purpose
This file is a GCC testsuite regression/coverage case tied to c/64279. Its main purpose is to exercise duplicated branch diagnostics under the exact source pattern encoded in the file. The harness requests `compile` mode, so the test succeeds or fails based on compilation diagnostics rather than runtime behavior.

## Important APIs/Data Structures
Defined functions: f. Important data structures and compile-time helpers: macros: A, B, I.

## Control Flow
Compilation enters the test through 1 local function definition(s), with the harness inspecting diagnostics emitted from expressions/statements inside those functions. Visible control-flow markers in the source: if=12, else=12, do=1, return=16. The expected outcome is annotation-driven: 4 expected warning annotation(s), 8 no-warning/no-error guard annotation(s).

## Dependencies
Harness options: -Wduplicated-branches. External symbols/types assumed by the test: int a[10], int g.

## Integration Points
The main integration point is the dejagnu annotation contract: `dg-do`, `dg-options`, and inline `dg-warning`/`dg-error`/`dg-bogus` markers tell the testsuite exactly which diagnostics must appear or must not appear.

## Risks
The primary risk is diagnostic drift: wording, location, or warning multiplicity can change when GCC front-end logic, folding, optimization, or pretty-printing changes. `dg-bogus` guards mean false positives are explicitly part of the regression surface, not just missing warnings. Several of these diagnostics depend on optimization or value-range reasoning, so false negatives can appear if folding/ranger behavior changes.

## Test/Build Signals
Build mode is `compile`. Key compiler switches: -Wduplicated-branches. 4 expected warning annotation(s), 8 no-warning/no-error guard annotation(s) Leading file comment signal: PR c/64279.
