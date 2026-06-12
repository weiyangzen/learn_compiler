# Research: sources/gcc/gcc/testsuite/c-c++-common/Wcast-function-type.c

## Purpose
This file is a GCC testsuite coverage case for warning and diagnostic behavior. Its main purpose is to exercise function pointer cast diagnostics under the exact source pattern encoded in the file. The harness requests `compile` mode, so the test succeeds or fails based on compilation diagnostics rather than runtime behavior.

## Important APIs/Data Structures
Defined functions: foo. Referenced declarations/hooks: f, int, void.

## Control Flow
Compilation enters the test through 1 local function definition(s), with the harness inspecting diagnostics emitted from expressions/statements inside those functions. Visible control-flow markers in the source: else=1, do=1. The expected outcome is annotation-driven: 2 expected warning annotation(s), 3 no-warning/no-error guard annotation(s).

## Dependencies
Harness options: -Wcast-function-type. Target/xfail gating appears in annotations: c .

## Integration Points
The main integration point is the dejagnu annotation contract: `dg-do`, `dg-options`, and inline `dg-warning`/`dg-error`/`dg-bogus` markers tell the testsuite exactly which diagnostics must appear or must not appear.

## Risks
The primary risk is diagnostic drift: wording, location, or warning multiplicity can change when GCC front-end logic, folding, optimization, or pretty-printing changes. `dg-bogus` guards mean false positives are explicitly part of the regression surface, not just missing warnings. Target predicates and xfail markers show that architecture/model-specific behavior is already a known risk boundary for the expected diagnostics.

## Test/Build Signals
Build mode is `compile`. Key compiler switches: -Wcast-function-type. 2 expected warning annotation(s), 3 no-warning/no-error guard annotation(s) Leading file comment signal: int f(long);.
