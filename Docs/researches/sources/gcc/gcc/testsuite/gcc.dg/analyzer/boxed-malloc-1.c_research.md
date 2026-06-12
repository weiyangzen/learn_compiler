# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/boxed-malloc-1.c

## Purpose
This file is a GCC analyzer testsuite input focused on ownership transfer for allocator-like APIs and the leak/double-free consequences of custom allocation contracts. It encodes the scenario through `boxed_malloc`, `boxed_free`, `test_1`, `test_2`, `test_3`, `test_4`, plus 40 more function(s). The expected signal is expressed through diagnostics such as `"double-'free' of 'ptr.value'"`; `"double-'free' of 'ptr.value'"`; `"dereference of possibly-NULL 'ptr.value' \\\[CWE-690\\\]"`; `"dereference of NULL 'iptr' \\\[CWE-476\\\]"`; `"use after 'free' of 'ptr.value'"`.

## Important APIs/Data Structures
Defined functions: `boxed_malloc`, `boxed_free`, `test_1`, `test_2`, `test_3`, `test_4`, `test_5`, `test_6`, `test_6a`, `test_7`, `test_8`, `test_9`, and 34 more. Named data structures/types: `struct boxed_ptr`, `struct coord`, `struct link`, `typedef value`. Notable called APIs/builtins: `foo`, `bar`, `could_free`, `cant_free`, `malloc`, `free`, `__builtin_memset`, `test_21`, `abort`, `__builtin_alloca`, `might_use_ptr`, `might_take_ownership`.

## Control Flow
The scenario is split across 46 defined functions, led by `boxed_malloc`, `boxed_free`, `test_1`, `test_2`, `test_3`, `test_4`, `test_5`, `test_6`, plus 38 more helpers. Control flow uses 19 `if` constructs, 3 `for` constructs, 2 `while` constructs, 4 `goto` constructs to force distinct analyzer states. Resource-release calls are intentionally placed on only some paths so the analyzer must distinguish safe and leaking executions.

## Dependencies
Includes: `stdlib.h`. Execution context is constrained by directives such as `dg-require-effective-target label_values`.

## Integration Points
DejaGnu expectations are attached inline through `dg-warning`, `dg-message`, `dg-bogus`, `dg-prune-output` directives.

## Risks
Primary regression risk is loss of precision around resource leak, double free/close, NULL dereference/use, uninitialized read, which would show up as missing warnings, changed note paths, or new false positives. `dg-bogus` expectations mean over-reporting is a first-class failure mode. Non-trivial language/target features are involved, so CFG lowering and target-specific modeling are part of the risk surface. Library summary drift would directly affect the expected analyzer state transitions.

## Test/Build Signals
dg-require-effective-target: `label_values`. dg-warning: `"double-'free' of 'ptr.value'"`; `"double-'free' of 'ptr.value'"`; `"dereference of possibly-NULL 'ptr.value' \\\[CWE-690\\\]"`; `"dereference of NULL 'iptr' \\\[CWE-476\\\]"`; `"use after 'free' of 'ptr.value'"`. dg-message: `"region created on stack here"`; `"region created on stack here"`; `"region created on stack here"`; `"region created here"`. dg-bogus: `"leak"`. dg-prune-output: `"\\\[-Wfree-nonheap-object"`.
