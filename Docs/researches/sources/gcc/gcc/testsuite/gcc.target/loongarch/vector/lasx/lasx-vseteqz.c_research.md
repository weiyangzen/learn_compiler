# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-vseteqz.c

## Purpose
This test checks whether GCC recognizes a loop-carried equality test pattern and lowers it using LASX vector set-equal-to-zero style operations plus a branch-on-nonzero sequence.

## Important APIs/Data Structures
- `foo(int N)` searches for an integer `i` such that `i * i == N`.
- The loop bound and comparison are scalar, but the expected backend pattern includes `xvset*.v` and `bcnez`.

## Control Flow
1. Iterate `i` from `0` through `N`.
2. If `i * i == N`, return `i`.
3. Otherwise return `-1` after the loop.
The optimizer is expected to exploit vector compare/set machinery for the equality testing pattern.

## Dependencies
- `-O3 -mlasx`.
- GCC optimization passes capable of vectorizing or pattern-matching the comparison.
- LoongArch backend support for `xvset*.v` and `bcnez`.

## Integration Points
- Sits between scalar loop optimization and backend branch/select lowering.
- Tests a predicate-creation pattern rather than explicit arithmetic intrinsics.

## Risks
- The source is scalar and compact, so the exact optimization path is heuristic-sensitive.
- The assembler scan is broad (`xvset.*.v`), which catches class-level behavior but not a precise opcode.

## Test/Build Signals
- Positive assembler signals: an `xvset.*.v` instruction and `bcnez`.
- Compile-only under `-O3 -mlasx`.
