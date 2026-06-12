# Research: sources/gcc/gcc/testsuite/c-c++-common/Wdangling-pointer-3.c

## Purpose
This file is a GCC testsuite regression/coverage case tied to middle-end/63272 - GCC should warn when using pointer to dead scoped. Its main purpose is to encode one narrowly scoped front-end or middle-end diagnostic scenario. The harness requests `compile` mode, so the test succeeds or fails based on compilation diagnostics rather than runtime behavior.

## Important APIs/Data Structures
Defined functions: nowarn_conditional, nowarn_conditional_memcpy, warn_conditional_block. Referenced declarations/hooks: memcpy, sink. Important data structures and compile-time helpers: typedefs: intptr_t, size_t; macros: EXTERN_C, EXTERN_C.

## Control Flow
Compilation enters the test through 3 local function definition(s), with the harness inspecting diagnostics emitted from expressions/statements inside those functions. Visible control-flow markers in the source: if=4, else=2, do=1, return=5. The expected outcome is annotation-driven: 1 expected warning annotation(s).

## Dependencies
Harness options: -O2 -Wall -Wno-maybe-uninitialized. External symbols/types assumed by the test: char a[5].

## Integration Points
The main integration point is the dejagnu annotation contract: `dg-do`, `dg-options`, and inline `dg-warning`/`dg-error`/`dg-bogus` markers tell the testsuite exactly which diagnostics must appear or must not appear.

## Risks
The primary risk is diagnostic drift: wording, location, or warning multiplicity can change when GCC front-end logic, folding, optimization, or pretty-printing changes. Several of these diagnostics depend on optimization or value-range reasoning, so false negatives can appear if folding/ranger behavior changes.

## Test/Build Signals
Build mode is `compile`. Key compiler switches: -O2 -Wall -Wno-maybe-uninitialized. 1 expected warning annotation(s) Leading file comment signal: PR middle-end/63272 - GCC should warn when using pointer to dead scoped.
