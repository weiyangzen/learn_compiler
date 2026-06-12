# Research: sources/gcc/fixincludes/tests/base/pthread.h

## Purpose
This fixture exercises `fixincludes` rewrites around thread initializers, incomplete struct references, GNU initializer forms, and C keyword collisions in vendor `pthread.h` implementations.

## Important APIs/Data Structures
- Macros: `PTHREAD_ONCE_INIT`, `PTHREAD_MUTEX_INITIALIZER`, `PTHREAD_COND_INITIALIZER`, `PTHREAD_RWLOCK_INITIALIZER`, `PTHREAD_RECURSIVE_MUTEX_INITIALIZER_NP`, `PTHREAD_ERRORCHECK_MUTEX_INITIALIZER_NP`, `PTHREAD_ADAPTIVE_MUTEX_INITIALIZER_NP`, `PTHREAD_RWLOCK_WRITER_NONRECURSIVE_INITIALIZER_NP`
- Declarations: `__sigsetjmp`, `pthread_kill`, `pthread_cancel`

## Control Flow
- The file is almost entirely preprocessor-driven. Independent `#if defined(...)` regions gate each repaired fragment, so the effective surface depends on which `fixincludes` test macro is injected by the harness.
- Nested feature tests further refine behavior for compiler mode and ABI boundaries, notably `__WORDSIZE`.

## Dependencies
- The semantic source of truth is the original fixture `fixinc/tests/inc/pthread.h` plus the `fixincludes` rule that rewrites it.
- Compile-time dependencies are mostly feature macros and language-mode toggles such as `__WORDSIZE`.

## Integration Points
- This file integrates with GCC's `fixincludes` regression suite rather than normal application code. The suite compares the transformed baseline against what the header-fix logic emits for the corresponding source fixture.
- The named checks map this file to specific platform/header repair families: `AIX_ONCE_INIT_1_CHECK`, `AIX_ONCE_INIT_2_CHECK`, `AIX_MUTEX_INITIALIZER_1_CHECK`, `AIX_COND_INITIALIZER_1_CHECK`, `AIX_RWLOCK_INITIALIZER_1_CHECK`, `AIX_PTHREAD_CHECK`, `GLIBC_MUTEX_INIT_CHECK`, `PTHREAD_INCOMPLETE_STRUCT_ARGUMENT_CHECK`, and additional related checks.
- Because it mirrors a standard or platform header namespace, failures here can propagate into front-end parsing, libc interop, or system-header compatibility during GCC builds and tests.

## Risks
- These declarations sit on low-level ABI boundaries, so even small signature or macro mismatches can break runtime behavior across libc, kernel, or threading layers.

## Test/Build Signals
- The header advertises itself as auto-edited expected output from `fixinc/tests/inc/pthread.h`.
- There is no standalone build recipe in this file; the meaningful signal is whether the `fixincludes` tests preprocess or compile the transformed header correctly under the corresponding `*_CHECK` conditions.
- Active checks in this fixture are `AIX_ONCE_INIT_1_CHECK`, `AIX_ONCE_INIT_2_CHECK`, `AIX_MUTEX_INITIALIZER_1_CHECK`, `AIX_COND_INITIALIZER_1_CHECK`, `AIX_RWLOCK_INITIALIZER_1_CHECK`, `AIX_PTHREAD_CHECK`, `GLIBC_MUTEX_INIT_CHECK`, `PTHREAD_INCOMPLETE_STRUCT_ARGUMENT_CHECK`, and additional related checks.
