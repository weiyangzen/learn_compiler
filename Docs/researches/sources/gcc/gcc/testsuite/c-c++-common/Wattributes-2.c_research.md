# Research: sources/gcc/gcc/testsuite/c-c++-common/Wattributes-2.c

## Purpose
This file is a GCC testsuite regression/coverage case tied to c/81566 - invalid attribute aligned accepted on functions. Its main purpose is to exercise attribute conflict diagnostics under the exact source pattern encoded in the file. The harness requests `compile` mode, so the test succeeds or fails based on compilation diagnostics rather than runtime behavior.

## Important APIs/Data Structures
Defined functions: falign32_2, falign64_3, ALIGN. Referenced declarations/hooks: falign64_4, ATTR. Important data structures and compile-time helpers: macros: ATTR, ALIGN.

## Control Flow
Compilation enters the test through 3 local function definition(s), with the harness inspecting diagnostics emitted from expressions/statements inside those functions. Visible control-flow markers in the source: do=1. The expected outcome is annotation-driven: 7 expected warning annotation(s), 2 contextual message/note annotation(s).

## Dependencies
Harness options: -Wall -Wattributes -ftrack-macro-expansion=0. Target/xfail gating appears in annotations: *-*-* .

## Integration Points
The main integration point is the dejagnu annotation contract: `dg-do`, `dg-options`, and inline `dg-warning`/`dg-error`/`dg-bogus` markers tell the testsuite exactly which diagnostics must appear or must not appear.

## Risks
The primary risk is diagnostic drift: wording, location, or warning multiplicity can change when GCC front-end logic, folding, optimization, or pretty-printing changes. Target predicates and xfail markers show that architecture/model-specific behavior is already a known risk boundary for the expected diagnostics.

## Test/Build Signals
Build mode is `compile`. Key compiler switches: -Wall -Wattributes -ftrack-macro-expansion=0. 7 expected warning annotation(s), 2 contextual message/note annotation(s) Leading file comment signal: PR c/81566 - invalid attribute aligned accepted on functions.
