# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sibcall-8.c

## Purpose
This runtime test checks correctness of calling through a pointer-to-function-pointer with `regparm(1)` on 32-bit x86 and the default ABI on x86-64.

## Important APIs/Data Structures
The macro `REGPARM` expands to `__attribute__((regparm(1)))` on non-`__x86_64__` targets. `foo` takes `int (REGPARM **bar)(void*)`, and `bar` is also the name of a static function used as the target.

## Control Flow
`main` initializes function pointer `p` to the static `bar` function, passes `&p` to `foo`, and aborts if `foo` returns nonzero. `foo` dereferences the function pointer and calls it with itself as the argument. The static `bar` returns whether the received argument differs from its own function address.

## Dependencies
It depends on `abort`, x86 calling conventions, and the compiler honoring the `regparm` attribute where applicable.

## Integration Points
This test validates a layered indirect-call case that combines address identity, pointer indirection, and alternate calling convention rules.

## Risks
The reused identifier name `bar` for both function and parameter can be confusing during maintenance. Like `sibcall-5.c`, it proves correctness of the generated call path, not necessarily that a tail call occurred.

## Test/Build Signals
Success is runtime completion with no abort under `-O2`.
