# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-71.c

## Purpose
This PR `middle-end/115352` test checks `__builtin_sub_overflow_p(0, b, (_BitInt(65)) 0)` for several 385-bit negative values that cannot fit in 65 bits. The expected result is overflow in every case.

## Important APIs/Data Structures
`foo(_BitInt(385) b)` is the only helper and directly returns the overflow predicate. No structs or globals are used.

## Control Flow
If `__BITINT_MAXWIDTH__ >= 385`, `main` calls `foo` four times with carefully chosen negative 385-bit literals and aborts unless each call returns nonzero.

## Dependencies
The file depends on `_BitInt` overflow builtins and correct interpretation of subtraction from zero in a narrower destination type.

## Integration Points
This is a middle-end overflow analysis regression, especially relevant when values are represented in a wide type but probed for representability in a much smaller signed type.

## Risks
If the compiler folds the subtraction using the source width instead of the probe width, or loses the sign bit structure of the literal, the builtin may incorrectly report no overflow.

## Test/Build Signals
Success signal: all four predicate checks are true. Build signal: the file is inactive without 385-bit support.
