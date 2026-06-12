# Research: sources/gcc/gcc/unique-argv.h

## Purpose
This header wraps a `char **argv` allocated by libiberty-style helpers in a simple RAII owner so GCC C++ code can manage argument vectors safely without manual `freeargv` calls on every exit path.

## Important APIs/Data Structures
The only data structure is `struct unique_argv` with field `char **m_argv`. Its API surface is the owning constructor, destructor, deleted copy operations, move constructor, move assignment, and `release()`.

## Control Flow
Lifetime is the main control path. Construction stores the raw pointer, destruction calls `freeargv(m_argv)`, move operations transfer ownership by nulling the source, and `release()` returns the raw pointer while disabling future automatic cleanup. The move assignment path first frees any currently owned vector before adopting the new one.

## Dependencies
The header assumes `freeargv` is declared by surrounding includes, likely from libiberty integration headers. It also depends on C++11 move semantics and `nullptr`.

## Integration Points
This wrapper is intended for GCC code that receives argument arrays from legacy C helpers but wants deterministic cleanup in C++ code. It integrates at API boundaries where ownership transfer of `argv` arrays is otherwise easy to leak or double-free.

## Risks
The wrapper is intentionally minimal, so it does not guard against passing non-`freeargv`-compatible allocations. Users must also respect moved-from state and avoid using `m_argv` directly after `release()`. Because the storage is public, callers can bypass the ownership discipline if they are careless.

## Test/Build Signals
There are no local tests in this header. Validation is mostly compile-time and by absence of leaks or double-frees in callers. Any failure would likely surface in memory-management tests or sanitizer runs of code using libiberty argv helpers.
