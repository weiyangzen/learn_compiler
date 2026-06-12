# Research: sources/gcc/gcc/testsuite/gm2/switches/makeall/fail/test.def

## Purpose
This negative `makeall` test declares a procedure with an untyped parameter, giving the front end a minimal signature that should be rejected under the tested switch/mode combination.

## Important APIs/Data Structures
- Module `test`.
- Procedure `IsSomeThing (a) : BOOLEAN;` where `a` lacks an explicit type.
- No imports or data types.

## Control Flow
- There is no runtime behavior.
- The compiler only needs to parse the signature and diagnose the missing parameter type.

## Dependencies
- Depends on GNU Modula-2 procedure-signature parsing and the `makeall` harness.

## Integration Points
- Used as a small invalid interface in the `switches/makeall/fail` suite.
- Likely paired with the passing version that adds a legal `ARRAY OF CHAR` parameter type.

## Risks
- Minimal files like this are easy to “fix” accidentally, destroying the intended negative signal.
- If parser permissiveness changes, this case may silently stop testing the intended diagnostic path.

## Test/Build Signals
- Directory `makeall/fail` means compilation failure is the expected result.
- The only meaningful signal is front-end rejection of the malformed parameter list.
