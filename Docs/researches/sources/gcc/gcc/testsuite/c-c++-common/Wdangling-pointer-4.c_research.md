# Research: sources/gcc/gcc/testsuite/c-c++-common/Wdangling-pointer-4.c

## Purpose
This file is a GCC testsuite regression/coverage case tied to middle-end/63272 - GCC should warn when using pointer to dead scoped. Its main purpose is to exercise dangling pointer diagnostics under the exact source pattern encoded in the file. The harness requests `compile` mode, so the test succeeds or fails based on compilation diagnostics rather than runtime behavior.

## Important APIs/Data Structures
Defined functions: nowarn_vla, warn_one_vla, warn_two_vlas_same_block, warn_two_vlas_in_series. Referenced declarations/hooks: sink.

## Control Flow
Compilation enters the test through 4 local function definition(s), with the harness inspecting diagnostics emitted from expressions/statements inside those functions. Visible control-flow markers in the source: for=1, do=1. The expected outcome is annotation-driven: 5 expected warning annotation(s), 5 contextual message/note annotation(s).

## Dependencies
Harness options: -O0 -Wall -ftrack-macro-expansion=0.

## Integration Points
The main integration point is the dejagnu annotation contract: `dg-do`, `dg-options`, and inline `dg-warning`/`dg-error`/`dg-bogus` markers tell the testsuite exactly which diagnostics must appear or must not appear.

## Risks
The primary risk is diagnostic drift: wording, location, or warning multiplicity can change when GCC front-end logic, folding, optimization, or pretty-printing changes. Several of these diagnostics depend on optimization or value-range reasoning, so false negatives can appear if folding/ranger behavior changes.

## Test/Build Signals
Build mode is `compile`. Key compiler switches: -O0 -Wall -ftrack-macro-expansion=0. 5 expected warning annotation(s), 5 contextual message/note annotation(s) Leading file comment signal: PR middle-end/63272 - GCC should warn when using pointer to dead scoped.
