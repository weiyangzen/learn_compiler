# Research: sources/gcc/gcc/testsuite/gcc.dg/asan/nosanitize-and-inline.c

## Purpose
This is a simplified version of what Emacs does internally, when marking its stack. It primarily checks sanitizer instrumentation, stack poisoning behavior, or emitted sanitizer helpers. The scenario is decomposed across 5 helper/test functions.

## Important APIs/Data Structures
Functions under test: static void mark_maybe_pointer(void *p); static inline void __attribute__((no_sanitize_address)) mark_memory (void **start, void **end); static void mark_stack(void); void garbage_collect(void); int main(void). File-scope objects or static assertions: static unsigned long sum; static void *stack_base.

## Control Flow
Defines 5 function(s): mark_maybe_pointer, __attribute__, mark_stack, garbage_collect, main. Observable branching/iteration constructs: if x1, for x1, return x1.

## Dependencies
Compiler-specific dependencies: GNU attributes.

## Integration Points
Harness mode: run. Integration is with the ASan suite, so poisoning markers, sanitizer helper calls, or use-after-scope instrumentation are first-class expectations.

## Risks
Attribute propagation and special-case semantic rules can change independently of surrounding syntax, producing unexpected behavior shifts.

## Test/Build Signals
Relevant directives/comments: /* { dg-do run } */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=0, skip-rules=0.
