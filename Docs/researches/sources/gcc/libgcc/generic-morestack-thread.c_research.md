# Research: sources/gcc/libgcc/generic-morestack-thread.c

## Purpose
`generic-morestack-thread.c` integrates libgcc’s split-stack runtime with pthreads. It ensures new threads created through `pthread_create` initialize split-stack state and release stack segments on thread exit.

## Important APIs/data structures
- Weak pthread declarations: `pthread_once`, `pthread_key_create`, `pthread_setspecific`, and `pthread_sigmask`.
- Static pthread state: `segment_list_key` and `create_key_once`.
- `struct pthread_create_args` carries the real thread entry point and argument through the wrapper.
- Exported wrapper: `__wrap_pthread_create`; external weak callee: `__real_pthread_create`.

## Control flow
- `create_key` runs once and creates a thread-specific-data key whose destructor is `free_segments`.
- `free_segments` blocks signals if possible and then calls `__morestack_release_segments` on the exiting thread’s segment chain.
- `__wrap_pthread_create` ensures key initialization, allocates a small argument package, and replaces the start routine with `stack_split_initialize_thread`.
- `stack_split_initialize_thread` calls `__stack_split_initialize`, stores `&__morestack_segments` in thread-specific storage, frees the wrapper args, and finally invokes the user’s real start routine.

## Dependencies
- Requires libc and pthread headers unless `inhibit_libc` disables compilation.
- Depends on `generic-morestack.h` and thread-local globals/functions defined in `generic-morestack.c`.
- Uses `malloc`, `free`, `abort`, `errno` constants, and signal APIs.

## Integration points
- Linked as part of split-stack support when using `-fsplit-stack` with pthread-based programs.
- Works with linker wrapping so calls to `pthread_create` route through `__wrap_pthread_create`.
- Shares segment metadata and failure handling with `generic-morestack.c`.

## Risks
- If a program bypasses the wrapped `pthread_create`, new threads may miss split-stack initialization.
- The wrapper relies on weak pthread symbols to avoid a hard `-lpthread` dependency, so availability and link-order details matter.
- Allocation failure returns `EAGAIN`, but most other initialization failures abort through `__morestack_fail`.

## Test/build signals
- Compilation is skipped entirely when `inhibit_libc` is set, which is an intentional build-mode signal.
- Runtime validation should include creating threads under `-fsplit-stack`, ensuring separate split-stack state per thread, and confirming segment cleanup on thread exit.
- Link-time evidence of correct integration is successful `pthread_create` wrapping with no unexpected hard dependency on `libpthread`.
