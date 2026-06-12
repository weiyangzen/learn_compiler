# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/zt0_state_3.c

## Purpose
This file is a targeted diagnostic for a subtle mixed-state call rule: a function that already has ZA state but not the same non-ZA state as its callee should get a specific explanatory message. Here `bar` shares both ZA and ZT0 while calling `foo`, which shares only ZT0.

## Important APIs/Data Structures
- The state annotations under test are `__arm_inout("zt0"), __arm_inout("za", "zt0")`.
- There are only two declarations, `foo` and `bar`, keeping the diagnostic surface intentionally minimal.
- The file expects `1` informational `dg-message` rather than an error, so it is checking explanatory wording on an otherwise accepted construct.

## Control Flow
`bar` contains a single call to `foo`. The value of the test is entirely in the attached `dg-message`, which must explain that the call shares state other than ZA from a function that already has ZA state.

## Dependencies
- No headers are included.
- The file depends on `#pragma GCC target "+sme2"` because ZT0 is an SME2 state.

## Integration Points
This integrates Arm state diagnostics with GCC's note/message emission logic. It helps preserve user-facing explanations for mixed-state interactions that are more nuanced than outright type conflicts.

## Risks
Because it checks a message rather than a codegen property, it is highly wording-sensitive and narrow in scope. It does not establish whether surrounding optimization or inlining keeps the same explanatory behavior.

## Test/Build Signals
- Target pragmas present: `#pragma GCC target "+sme2"`.
- Diagnostic expectations: 0 errors, 0 warnings, 1 messages, 0 `dg-bogus` guards, and 0 xfail markers.
- Build-shaping options are embedded in the source via `// { dg-options "" }`.
