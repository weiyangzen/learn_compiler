# Research: sources/gcc/gcc/testsuite/jit.dg/test-volatile.c
## Purpose
Checks reading from a volatile-qualified integer through generated code.

## Important APIs/Data Structures
Uses host global `volatile int the_volatile`, derives a volatile-qualified JIT type via `gcc_jit_type_get_volatile`, constructs a pointer constant to the host variable, dereferences it, and returns the value from exported `test_using_volatile`.

## Control Flow
`create_code` builds the volatile load function with a single return block. `verify_code` resolves it, assigns `42` to the host volatile global, calls the generated function, and confirms the returned value is `42`.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and a host global in the same file.

## Integration Points
This integrates host-address constants, qualified pointer types, and generated volatile memory reads.

## Risks
Qualifier loss would reduce the test to an ordinary load, though the runtime value would still likely match. The main coverage is that volatile-qualified types can be formed and dereferenced.

## Test/Build Signals
The runtime signal is successful symbol lookup and exact return of the host-set value `42`.
