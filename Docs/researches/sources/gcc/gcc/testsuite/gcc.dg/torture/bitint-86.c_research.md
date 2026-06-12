# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-86.c

## Purpose
This PR `middle-end/123635` file is a `bitintext.h`-driven regression for addition and subtraction across signed and unsigned 513-bit values, with results stored both in 513-bit globals and widened 1025-bit globals. It checks arithmetic correctness plus the observable representation of the results.

## Important APIs/Data Structures
Globals `a` through `h` are 513-bit values and `i` through `p` are 1025-bit values. After including `../bitintext.h`, helper `f1` computes `+` and `-` into the 513-bit globals and calls `BEXTC` on each, while `f2` repeats the operations into the 1025-bit globals and validates them the same way.

## Control Flow
`main` seeds every global with alternating `0x55`/`0xaa` byte patterns via `__builtin_memset`, calls `f1` with one set of signed and unsigned literals, reinitializes the widened globals with the same poison patterns, and then calls `f2` with the same operands.

## Dependencies
The file depends on `bitintext.h`, large `_BitInt` arithmetic, and `memset` poisoning to ensure the helpers overwrite every relevant byte before `BEXTC` inspects them.

## Integration Points
This integrates arithmetic lowering with the shared extraction harness and specifically tests both same-width and widened destinations for the same operations.

## Risks
Likely failure modes are incomplete stores into the globals, wrong sign/zero extension when widening to 1025 bits, or arithmetic errors in the 513-bit operations themselves.

## Test/Build Signals
Success signal: all `BEXTC` checks inside `f1` and `f2` pass. Build signal: the test requires `__BITINT_MAXWIDTH__ >= 1025`.
