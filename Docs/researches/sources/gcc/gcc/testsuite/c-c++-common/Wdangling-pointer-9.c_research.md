# Research: sources/gcc/gcc/testsuite/c-c++-common/Wdangling-pointer-9.c

## Purpose
This file is a GCC testsuite regression/coverage case tied to middle-end/106080. Its main purpose is to exercise dangling pointer diagnostics under the exact source pattern encoded in the file. The harness requests `compile` mode, so the test succeeds or fails based on compilation diagnostics rather than runtime behavior.

## Important APIs/Data Structures
Defined functions: foo.

## Control Flow
Compilation enters the test through 1 local function definition(s), with the harness inspecting diagnostics emitted from expressions/statements inside those functions. Visible control-flow markers in the source: do=1. The expected outcome is annotation-driven: 1 no-warning/no-error guard annotation(s).

## Dependencies
Harness options: -O2 -Wdangling-pointer.

## Integration Points
The main integration point is the dejagnu annotation contract: `dg-do`, `dg-options`, and inline `dg-warning`/`dg-error`/`dg-bogus` markers tell the testsuite exactly which diagnostics must appear or must not appear.

## Risks
The primary risk is diagnostic drift: wording, location, or warning multiplicity can change when GCC front-end logic, folding, optimization, or pretty-printing changes. `dg-bogus` guards mean false positives are explicitly part of the regression surface, not just missing warnings. Several of these diagnostics depend on optimization or value-range reasoning, so false negatives can appear if folding/ranger behavior changes.

## Test/Build Signals
Build mode is `compile`. Key compiler switches: -O2 -Wdangling-pointer. 1 no-warning/no-error guard annotation(s) Leading file comment signal: PR middle-end/106080.
