# Research: sources/gcc/gcc/testsuite/c-c++-common/Wbidi-chars-5.c

## Purpose
This file is a GCC testsuite regression/coverage case tied to preprocessor/103026. Its main purpose is to exercise bidirectional text diagnostics under the exact source pattern encoded in the file. The harness requests `compile` mode, so the test succeeds or fails based on compilation diagnostics rather than runtime behavior.

## Important APIs/Data Structures
Defined functions: g1, g2.

## Control Flow
Compilation enters the test through 2 local function definition(s), with the harness inspecting diagnostics emitted from expressions/statements inside those functions. Visible control-flow markers in the source: for=1, do=1. The expected outcome is annotation-driven: 11 expected warning annotation(s), 66 no-warning/no-error guard annotation(s). In the bidi character cases, lexical layout and comment/string/token boundaries are part of the control flow of the preprocessor/parser itself, so line placement matters more than runtime execution.

## Dependencies
Harness options: -Wbidi-chars=unpaired,ucn -Wno-multichar -Wno-overflow. Target/xfail gating appears in annotations: *-*-* .

## Integration Points
The main integration point is the dejagnu annotation contract: `dg-do`, `dg-options`, and inline `dg-warning`/`dg-error`/`dg-bogus` markers tell the testsuite exactly which diagnostics must appear or must not appear.

## Risks
The primary risk is diagnostic drift: wording, location, or warning multiplicity can change when GCC front-end logic, folding, optimization, or pretty-printing changes. `dg-bogus` guards mean false positives are explicitly part of the regression surface, not just missing warnings. Target predicates and xfail markers show that architecture/model-specific behavior is already a known risk boundary for the expected diagnostics. Whitespace, Unicode controls, and source-location bookkeeping are brittle here; even innocuous formatting changes can invalidate the intended line binding.

## Test/Build Signals
Build mode is `compile`. Key compiler switches: -Wbidi-chars=unpaired,ucn -Wno-multichar -Wno-overflow. 11 expected warning annotation(s), 66 no-warning/no-error guard annotation(s) Leading file comment signal: PR preprocessor/103026.
