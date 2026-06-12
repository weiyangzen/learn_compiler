# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/za_state_8.c

## Purpose
This file checks a smaller locally-streaming/new-ZA transition that mixes a non-streaming callee, explicit `svzero_za()`, and a streaming shared-ZA callee. The point is to ensure GCC materializes ZA state and TPIDR2 setup before entering the streaming callee path even when the function also makes a normal call.

## Important APIs/Data Structures
- Relevant interfaces are `svzero_za` plus the attributes `__arm_inout("za"), __arm_new("za")`.
- The function `foo` is the only body under test and returns its input pointer after the stateful call sequence.
- Helper callees split into `callee_ns()` for normal mode and `callee_s()` for `__arm_streaming __arm_inout("za")` mode.

## Control Flow
`foo` first calls `callee_ns`, then zeroes ZA explicitly with `svzero_za()`, then calls the streaming shared-ZA callee, and finally returns the original pointer. The `check-function-bodies` regex is short and only insists that `smstart za` and TPIDR2 setup appear in the right region of the function.

## Dependencies
- Depends on `<arm_sme.h>` for `svzero_za`.
- Uses the SME2 target pragma and `check-function-bodies` harness.

## Integration Points
This integrates mode switching between non-streaming and locally-streaming code in the presence of explicit ZA mutation. It is a good smoke test for frontend attributes feeding the right backend calling convention.

## Risks
Coverage is intentionally shallow: one function and a loose asm regex. It can miss subtler restore/teardown bugs that would only show up in more complex control flow.

## Test/Build Signals
- Includes: `arm_sme.h`.
- Uses `check-function-bodies` to match complete emitted asm blocks instead of only spot-checking mnemonics.
- Build-shaping options are embedded in the source via `// { dg-options "-O -fomit-frame-pointer -fno-optimize-sibling-calls" }`.
- Representative matched asm mnemonics: `foo, smstart, msr`.
