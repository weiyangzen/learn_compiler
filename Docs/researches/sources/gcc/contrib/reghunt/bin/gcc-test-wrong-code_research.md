# Research: sources/gcc/contrib/reghunt/bin/gcc-test-wrong-code

## Purpose
Implements a `reghunt` predicate for miscompilation bugs where the testcase compiles but the produced executable behaves incorrectly.

## Important APIs/Data Structures
Uses the configured test compiler and testcase, writes compiler/runtime output to a per-ID log, and treats `./a.out` as the produced executable to evaluate.

## Control Flow
The script compiles the testcase, treating compile failure as infrastructure error. It then runs `./a.out`; abnormal runtime termination returns `REG_FAIL`, while a clean run returns `REG_PASS`.

## Dependencies
Requires a compiler that emits `a.out`, a runnable host/target setup, and a testcase whose success/failure is encoded in program exit status or self-checking behavior.

## Integration Points
This is the generic wrong-code predicate used when the testcase embeds its own correctness oracle, often via `abort()`.

## Risks
It assumes the executable name is `a.out` and that runtime environment differences do not mask or create failures. Nonzero exits are all treated as miscompilation, even if caused by unrelated runtime issues.

## Test/Build Signals
The compile/run log and exit code communicate outcome to `reg-hunt`.
