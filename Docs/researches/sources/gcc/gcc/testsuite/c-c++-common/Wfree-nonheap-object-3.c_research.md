# Research: sources/gcc/gcc/testsuite/c-c++-common/Wfree-nonheap-object-3.c

## Purpose
This file is a GCC testsuite regression/coverage case tied to middle-end/98166: bogus -Wmismatched-dealloc on user-defined allocator. Its main purpose is to encode one narrowly scoped front-end or middle-end diagnostic scenario. The harness requests `compile` mode, so the test succeeds or fails based on compilation diagnostics rather than runtime behavior.

## Important APIs/Data Structures
Defined functions: alloc_int, test_nowarn_int, dealloc_long, test_nowarn_long, test_nowarn_float. Referenced declarations/hooks: alloc_long, alloc_float. Important data structures and compile-time helpers: attributes under test: malloc (__builtin_free; malloc (dealloc_long; always_inline; malloc (dealloc_float; compiler builtins touched directly: __builtin_free, __builtin_malloc.

## Control Flow
Compilation enters the test through 5 local function definition(s), with the harness inspecting diagnostics emitted from expressions/statements inside those functions. Visible control-flow markers in the source: do=1, return=1. The expected outcome is annotation-driven: 4 expected warning annotation(s), 1 contextual message/note annotation(s).

## Dependencies
Harness options: -Wall.

## Integration Points
The main integration point is the dejagnu annotation contract: `dg-do`, `dg-options`, and inline `dg-warning`/`dg-error`/`dg-bogus` markers tell the testsuite exactly which diagnostics must appear or must not appear. The file also integrates with specific parser/front-end hooks through attributes, builtins, or pragmas, so it is sensitive to semantic analysis order and diagnostic deduplication behavior.

## Risks
The primary risk is diagnostic drift: wording, location, or warning multiplicity can change when GCC front-end logic, folding, optimization, or pretty-printing changes.

## Test/Build Signals
Build mode is `compile`. Key compiler switches: -Wall. 4 expected warning annotation(s), 1 contextual message/note annotation(s) Leading file comment signal: PR middle-end/98166: bogus -Wmismatched-dealloc on user-defined allocator.
