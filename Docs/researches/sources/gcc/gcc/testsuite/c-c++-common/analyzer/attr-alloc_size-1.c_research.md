# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/attr-alloc_size-1.c

## Purpose
This file is a static-analyzer memory/lifetime scenario built around allocation, deallocation, and object size reasoning. It attaches GCC attributes directly to declarations so the diagnostic engine inspects explicit metadata, not inferred behavior alone.

## Important APIs/Data Structures
- Functions defined: `test_one_arg_concrete_int_ptr(void)`, `test_one_arg_concrete(void)`, `test_one_arg_symbolic(size_t sz)`, `test_two_args_concrete(void)`, `test_two_args_symbolic_first(size_t sz)`, `test_two_args_symbolic_second(size_t sz)`, `test_two_args_symbolic_both(size_t a, size_t b)`, `test_one_arg_concrete_fnptr(my_alloc_t fnptr)`.
- Key calls/builtins: `__analyzer_dump_capacity`, `__attribute__`, `alloc_size`, `my_alloc_2`, `my_alloc`, `fnptr`.
- Important data structures/types: typedefs `size_t`.

## Control Flow
The executable surface is split across 9 function definition(s): `test_one_arg_concrete_int_ptr`, `test_one_arg_concrete`, `test_one_arg_symbolic`, `test_two_args_concrete`, `test_two_args_symbolic_first`, `test_two_args_symbolic_second`. Control flow is intentionally compact and diagnostic-driven, with 1 returns.

## Dependencies
- Includes: `"../../gcc.dg/analyzer/analyzer-decls.h"`.
- External/compiler dependencies: extern declarations `__attribute__`; analyzer helper intrinsics declared for the testsuite.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.

## Risks
- The test is coupled to exact diagnostic wording; changes near `allocated buffer size is not a multiple of the pointee's size` can break the expectation even if the underlying warning remains semantically correct.
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 81; function definitions: 9; includes: 1.
- Expected diagnostic directives: 19 warnings.
