# Research: sources/gcc/gcc/testsuite/c-c++-common/Wimplicit-fallthrough-36.c

## Purpose
This file is a GCC testsuite regression/coverage case tied to c/79153. Its main purpose is to exercise implicit fallthrough diagnostics under the exact source pattern encoded in the file. The harness requests `compile` mode, so the test succeeds or fails based on compilation diagnostics rather than runtime behavior.

## Important APIs/Data Structures
Defined functions: test.

## Control Flow
Compilation enters the test through 1 local function definition(s), with the harness inspecting diagnostics emitted from expressions/statements inside those functions. Visible control-flow markers in the source: switch=6, do=1, return=19, break=2, case=23. The expected outcome is annotation-driven: 3 expected warning annotation(s), 2 no-warning/no-error guard annotation(s), 3 contextual message/note annotation(s). In the fallthrough cases, switch-case adjacency and placement of fallthrough attributes/comments are the core control-flow facts the warning pass must preserve.

## Dependencies
Harness options: -Wimplicit-fallthrough.

## Integration Points
The main integration point is the dejagnu annotation contract: `dg-do`, `dg-options`, and inline `dg-warning`/`dg-error`/`dg-bogus` markers tell the testsuite exactly which diagnostics must appear or must not appear.

## Risks
The primary risk is diagnostic drift: wording, location, or warning multiplicity can change when GCC front-end logic, folding, optimization, or pretty-printing changes. `dg-bogus` guards mean false positives are explicitly part of the regression surface, not just missing warnings.

## Test/Build Signals
Build mode is `compile`. Key compiler switches: -Wimplicit-fallthrough. 3 expected warning annotation(s), 2 no-warning/no-error guard annotation(s), 3 contextual message/note annotation(s) Leading file comment signal: PR c/79153.
