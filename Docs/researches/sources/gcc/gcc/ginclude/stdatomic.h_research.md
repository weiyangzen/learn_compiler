# Research: sources/gcc/gcc/ginclude/stdatomic.h

## Purpose
This header provides GCC's implementation of the C11/C23 `<stdatomic.h>` interface. It maps the standard atomics API onto GCC `__atomic` builtins and predefined lock-free capability macros.

## Important APIs/Data Structures
- `memory_order` enum mapped to `__ATOMIC_*` constants.
- Atomic typedef family such as `atomic_int`, `atomic_uintptr_t`, `atomic_size_t`, and `atomic_flag`.
- Initialization helpers: `ATOMIC_VAR_INIT`, `atomic_init`, `ATOMIC_FLAG_INIT`.
- Operation macros: `atomic_store[_explicit]`, `atomic_load[_explicit]`, `atomic_exchange[_explicit]`, `atomic_compare_exchange_{strong,weak}[_explicit]`, fetch-and-op macros, `atomic_thread_fence`, `atomic_signal_fence`, `atomic_is_lock_free`.

## Control Flow
There is no runtime implementation body in the header; all behavior is expressed through builtins and statement-expression macros. The macros normalize types using `__auto_type`, create temporary values where the generic `__atomic_*` interfaces require addresses, and then dispatch to GCC builtins with the requested memory order.

## Dependencies
It depends on `_Atomic`, `_Bool`, numerous predefined integer type macros, GCC's `__atomic_*` builtins, statement expressions, and lock-free capability macros such as `__GCC_ATOMIC_INT_LOCK_FREE`.

## Integration Points
This header is an installed interface for C programs. Internally it demonstrates how GCC exposes generic atomics independent of target lock-free width, letting the compiler fold to lock-free operations when possible.

## Risks
The API is highly compiler-extension-sensitive. It assumes support for `__auto_type` and GNU statement expressions, so it is specific to GCC-compatible compilation. Memory-order misuse is also easy at the call site; the header only forwards semantics, it does not validate them.

## Test/Build Signals
Compile tests across language versions and targets are important, especially for type-generic macros and `atomic_flag`. Target execution tests around fences, compare-exchange, and lock-free macros provide the main semantic signal.
