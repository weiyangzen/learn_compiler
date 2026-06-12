# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-dynamic-object-size-0.c

## Purpose
Testsuite role: `run`. This is the primary runtime matrix for `__builtin_dynamic_object_size`, covering direct allocation builtins, allocator attributes, conditionals, copies, pointer arithmetic, flexible members, and PR-style regressions.

## Important APIs/Data Structures
Key builtin coverage: __builtin_abort, __builtin_malloc, __builtin_calloc, __builtin_dynamic_object_size, __builtin_free, __builtin_memcpy, __builtin_strlen, __builtin_alloca, and 3 more The test exercises dynamic-object-size modes 0, 1, 2. Defined functions: alloc_func_long, alloc_func, calloc_func, unknown_allocator, test_unknown, test_malloc, test_builtin_malloc, test_builtin_malloc_cond, and 48 more. Notable data/layout artifacts: structs dynarray_struct, dynarray_struct2, S2, S1, TV4; typedefs size_t; macros abort, DEFSTRUCT. Harness directives present: dg-do, dg-options, dg-require-effective-target, dg-additional-options, dg-warning.

## Control Flow
The file is organized as many focused helpers that allocate storage, compute `__builtin_dynamic_object_size`, then free or return. `main` walks a long assertion matrix over allocators, PHI merges, member accesses, VLAs, string helpers, and regression-specific edge cases.

## Dependencies
Includes "builtin-object-size-common.h". Harness dependencies: dg-options=-O2; dg-additional-options=-DSKIP_STRNDUP" { target { ! strndup; dg-require-effective-target=size20plus.

## Integration Points
The file plugs into GCC's builtin object-size validation path and, depending on directives, checks either runtime semantics or specific tree-dump/assembler transformations in the middle end.

## Risks
The test is sensitive to exact diagnostic wording or warning selection: -Wstringop-overflow=. Target gating means failures may be configuration-specific rather than universally reproducible.

## Test/Build Signals
Primary mode: run. Key options: -O2, -DSKIP_STRNDUP" { target { ! strndup.
