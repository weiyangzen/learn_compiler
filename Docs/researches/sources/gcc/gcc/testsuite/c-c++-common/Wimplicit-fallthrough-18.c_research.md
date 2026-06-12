# Research: sources/gcc/gcc/testsuite/c-c++-common/Wimplicit-fallthrough-18.c

## Purpose
This file is a GCC testsuite regression/coverage case tied to c/7652. Its main purpose is to exercise implicit fallthrough diagnostics under the exact source pattern encoded in the file. The harness requests `compile` mode, so the test succeeds or fails based on compilation diagnostics rather than runtime behavior.

## Important APIs/Data Structures
Defined functions: g, h. Referenced declarations/hooks: f.

## Control Flow
Compilation enters the test through 2 local function definition(s), with the harness inspecting diagnostics emitted from expressions/statements inside those functions. Visible control-flow markers in the source: switch=2, if=2, for=1, while=1, do=2, return=4, break=2, case=4. The expected outcome is annotation-driven: 2 expected warning annotation(s). In the fallthrough cases, switch-case adjacency and placement of fallthrough attributes/comments are the core control-flow facts the warning pass must preserve.

## Dependencies
Harness options: -Wimplicit-fallthrough.

## Integration Points
The main integration point is the dejagnu annotation contract: `dg-do`, `dg-options`, and inline `dg-warning`/`dg-error`/`dg-bogus` markers tell the testsuite exactly which diagnostics must appear or must not appear.

## Risks
The primary risk is diagnostic drift: wording, location, or warning multiplicity can change when GCC front-end logic, folding, optimization, or pretty-printing changes.

## Test/Build Signals
Build mode is `compile`. Key compiler switches: -Wimplicit-fallthrough. 2 expected warning annotation(s) Leading file comment signal: PR c/7652.
