# Research: sources/gcc/gcc/testsuite/c-c++-common/Wfree-nonheap-object.c

## Purpose
This file is a GCC testsuite coverage case for warning and diagnostic behavior. Its main purpose is to encode one narrowly scoped front-end or middle-end diagnostic scenario. The harness requests `compile` mode, so the test succeeds or fails based on compilation diagnostics rather than runtime behavior.

## Important APIs/Data Structures
Defined functions: test_nowarm, test_warn. Referenced declarations/hooks: f, free, g. Important data structures and compile-time helpers: attributes under test: malloc (__builtin_free; malloc (free; compiler builtins touched directly: __builtin_free.

## Control Flow
Compilation enters the test through 2 local function definition(s), with the harness inspecting diagnostics emitted from expressions/statements inside those functions. Visible control-flow markers in the source: if=2, do=1. The expected outcome is annotation-driven: 4 expected warning annotation(s).

## Dependencies
Harness options: -Wall.

## Integration Points
The main integration point is the dejagnu annotation contract: `dg-do`, `dg-options`, and inline `dg-warning`/`dg-error`/`dg-bogus` markers tell the testsuite exactly which diagnostics must appear or must not appear. The file also integrates with specific parser/front-end hooks through attributes, builtins, or pragmas, so it is sensitive to semantic analysis order and diagnostic deduplication behavior.

## Risks
The primary risk is diagnostic drift: wording, location, or warning multiplicity can change when GCC front-end logic, folding, optimization, or pretty-printing changes.

## Test/Build Signals
Build mode is `compile`. Key compiler switches: -Wall. 4 expected warning annotation(s) Leading file comment signal: Verify that built-in forms of functions can be used interchangeably.
