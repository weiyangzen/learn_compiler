# Research: sources/gcc/gcc/testsuite/c-c++-common/Wdangling-pointer-7.c

## Purpose
This file is a GCC testsuite regression/coverage case tied to tree-optimization/104715. Its main purpose is to exercise dangling pointer diagnostics under the exact source pattern encoded in the file. The harness requests `compile` mode, so the test succeeds or fails based on compilation diagnostics rather than runtime behavior.

## Important APIs/Data Structures
Defined functions: foo, bar, baz. Important data structures and compile-time helpers: compiler builtins touched directly: __builtin_strcat, __builtin_strpbrk, __builtin_strstr.

## Control Flow
Compilation enters the test through 3 local function definition(s), with the harness inspecting diagnostics emitted from expressions/statements inside those functions. Visible control-flow markers in the source: do=1, return=3. The expected outcome is annotation-driven: 3 no-warning/no-error guard annotation(s).

## Dependencies
Harness options: -Wdangling-pointer.

## Integration Points
The main integration point is the dejagnu annotation contract: `dg-do`, `dg-options`, and inline `dg-warning`/`dg-error`/`dg-bogus` markers tell the testsuite exactly which diagnostics must appear or must not appear. The file also integrates with specific parser/front-end hooks through attributes, builtins, or pragmas, so it is sensitive to semantic analysis order and diagnostic deduplication behavior.

## Risks
The primary risk is diagnostic drift: wording, location, or warning multiplicity can change when GCC front-end logic, folding, optimization, or pretty-printing changes. `dg-bogus` guards mean false positives are explicitly part of the regression surface, not just missing warnings. Several of these diagnostics depend on optimization or value-range reasoning, so false negatives can appear if folding/ranger behavior changes.

## Test/Build Signals
Build mode is `compile`. Key compiler switches: -Wdangling-pointer. 3 no-warning/no-error guard annotation(s) Leading file comment signal: PR tree-optimization/104715.
