# Research: sources/gcc/gcc/testsuite/c-c++-common/Wfree-nonheap-object-2.c

## Purpose
This file is a GCC testsuite regression/coverage case tied to middle-end/98166: bogus -Wmismatched-dealloc on user-defined allocator. Its main purpose is to exercise freeing non-heap object diagnostics under the exact source pattern encoded in the file. The harness requests `compile` mode, so the test succeeds or fails based on compilation diagnostics rather than runtime behavior.

## Important APIs/Data Structures
Defined functions: alloc_int, test_nowarn_int, dealloc_long, test_nowarn_long. Referenced declarations/hooks: alloc_long. Important data structures and compile-time helpers: attributes under test: malloc (__builtin_free; malloc (dealloc_long; compiler builtins touched directly: __builtin_free, __builtin_malloc.

## Control Flow
Compilation enters the test through 4 local function definition(s), with the harness inspecting diagnostics emitted from expressions/statements inside those functions. Visible control-flow markers in the source: do=1, return=1. The expected outcome is annotation-driven: 3 expected warning annotation(s).

## Dependencies
Harness options: -O2 -Wall.

## Integration Points
The main integration point is the dejagnu annotation contract: `dg-do`, `dg-options`, and inline `dg-warning`/`dg-error`/`dg-bogus` markers tell the testsuite exactly which diagnostics must appear or must not appear. The file also integrates with specific parser/front-end hooks through attributes, builtins, or pragmas, so it is sensitive to semantic analysis order and diagnostic deduplication behavior.

## Risks
The primary risk is diagnostic drift: wording, location, or warning multiplicity can change when GCC front-end logic, folding, optimization, or pretty-printing changes.

## Test/Build Signals
Build mode is `compile`. Key compiler switches: -O2 -Wall. 3 expected warning annotation(s) Leading file comment signal: PR middle-end/98166: bogus -Wmismatched-dealloc on user-defined allocator.
