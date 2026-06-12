# Research: sources/gcc/gcc/testsuite/c-c++-common/Wdangling-else-3.c

## Purpose
This file is a GCC testsuite coverage case for warning and diagnostic behavior. Its main purpose is to encode one narrowly scoped front-end or middle-end diagnostic scenario. The harness requests `compile` mode, so the test succeeds or fails based on compilation diagnostics rather than runtime behavior.

## Important APIs/Data Structures
Defined functions: foo. Referenced declarations/hooks: bar.

## Control Flow
Compilation enters the test through 1 local function definition(s), with the harness inspecting diagnostics emitted from expressions/statements inside those functions. Visible control-flow markers in the source: if=2, else=2, do=1. The expected outcome is annotation-driven: 1 no-warning/no-error guard annotation(s).

## Dependencies
Harness options: -Wparentheses -Wno-dangling-else.

## Integration Points
The main integration point is the dejagnu annotation contract: `dg-do`, `dg-options`, and inline `dg-warning`/`dg-error`/`dg-bogus` markers tell the testsuite exactly which diagnostics must appear or must not appear.

## Risks
The primary risk is diagnostic drift: wording, location, or warning multiplicity can change when GCC front-end logic, folding, optimization, or pretty-printing changes. `dg-bogus` guards mean false positives are explicitly part of the regression surface, not just missing warnings.

## Test/Build Signals
Build mode is `compile`. Key compiler switches: -Wparentheses -Wno-dangling-else. 1 no-warning/no-error guard annotation(s) Leading file comment signal: void bar (int);.
