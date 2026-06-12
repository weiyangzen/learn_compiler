# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sibcall-2.c

## Purpose
This ia32 compile-only test exercises sibling-call generation when the callee is selected conditionally after a local stack object has been used. It guards against an indirect tail call being lowered through a bad `%eax` form.

## Important APIs/Data Structures
The file declares external functions `doo1`, `doo2`, and `bar`. The interesting local object is `char s[256]`, which forces stack usage before the tail call candidate.

## Control Flow
`foo` allocates `s`, calls `bar(s)`, then returns either `doo1(a)` or `doo2(a)` through a conditional expression. GCC may optimize the final call into a sibling call if the stack state permits it. The assembly check forbids `call .%eax`, with an xfail marker acknowledging known instability.

## Dependencies
It depends on ia32 calling conventions, stack cleanup rules, and indirect call lowering.

## Integration Points
This test combines stack frame pressure with indirect tail-call formation, making it a useful guard against regressions in sibcall eligibility logic.

## Risks
The directive is xfailed for all targets, signaling that the exact expected form is historically fragile. The test mostly documents a desired direction rather than a universally stable guarantee.

## Test/Build Signals
Success is compile-only on ia32, with the assembler ideally avoiding `call .%eax`; failures are currently tolerated via xfail.
