# Research: sources/gcc/gcc/testsuite/c-c++-common/Wduplicated-branches-15.c

## Purpose
This file is a GCC testsuite regression/coverage case tied to c/97125. Its main purpose is to exercise duplicated branch diagnostics under the exact source pattern encoded in the file. The harness requests `compile` mode, so the test succeeds or fails based on compilation diagnostics rather than runtime behavior.

## Important APIs/Data Structures
Defined functions: fn1, fn2, fn3. Referenced declarations/hooks: foo, switch, while.

## Control Flow
Compilation enters the test through 3 local function definition(s), with the harness inspecting diagnostics emitted from expressions/statements inside those functions. Visible control-flow markers in the source: switch=1, if=3, else=3, for=1, while=1, do=1.

## Dependencies
Harness options: -Wduplicated-branches.

## Integration Points
The main integration point is the dejagnu annotation contract: `dg-do`, `dg-options`, and inline `dg-warning`/`dg-error`/`dg-bogus` markers tell the testsuite exactly which diagnostics must appear or must not appear.

## Risks
The primary risk is diagnostic drift: wording, location, or warning multiplicity can change when GCC front-end logic, folding, optimization, or pretty-printing changes. Several of these diagnostics depend on optimization or value-range reasoning, so false negatives can appear if folding/ranger behavior changes.

## Test/Build Signals
Build mode is `compile`. Key compiler switches: -Wduplicated-branches. No explicit dg-warning/dg-error annotations were found; the file still participates in testsuite harness expectations through its directives and source shape. Leading file comment signal: PR c/97125.
