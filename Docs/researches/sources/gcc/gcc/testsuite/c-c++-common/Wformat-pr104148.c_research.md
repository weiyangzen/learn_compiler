# Research: sources/gcc/gcc/testsuite/c-c++-common/Wformat-pr104148.c

## Purpose
This file is a GCC testsuite regression/coverage case tied to c++/104148. Its main purpose is to exercise format string diagnostics under the exact source pattern encoded in the file. The harness requests `compile` mode, so the test succeeds or fails based on compilation diagnostics rather than runtime behavior.

## Important APIs/Data Structures
Defined functions: baz. Referenced declarations/hooks: bar. Important data structures and compile-time helpers: attributes under test: format_arg(1; format(printf, 1, 2.

## Control Flow
Compilation enters the test through 1 local function definition(s), with the harness inspecting diagnostics emitted from expressions/statements inside those functions. Visible control-flow markers in the source: do=1. The expected outcome is annotation-driven: 22 expected warning annotation(s).

## Dependencies
Harness options: -Wformat. Target/xfail gating appears in annotations: *-*-* .

## Integration Points
The main integration point is the dejagnu annotation contract: `dg-do`, `dg-options`, and inline `dg-warning`/`dg-error`/`dg-bogus` markers tell the testsuite exactly which diagnostics must appear or must not appear. The file also integrates with specific parser/front-end hooks through attributes, builtins, or pragmas, so it is sensitive to semantic analysis order and diagnostic deduplication behavior.

## Risks
The primary risk is diagnostic drift: wording, location, or warning multiplicity can change when GCC front-end logic, folding, optimization, or pretty-printing changes. Target predicates and xfail markers show that architecture/model-specific behavior is already a known risk boundary for the expected diagnostics.

## Test/Build Signals
Build mode is `compile`. Key compiler switches: -Wformat. 22 expected warning annotation(s) Leading file comment signal: PR c++/104148.
