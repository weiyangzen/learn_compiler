# Research: sources/gcc/contrib/reghunt/bin/gcc-test-compiler-hangs

## Purpose
Implements a `reghunt` predicate for bugs where the compiler hangs on a testcase.

## Important APIs/Data Structures
Uses a background `sleep` plus `SIGUSR1` trap to detect hangs after `SLEEPCNT=10` seconds. Standard `REG_*` environment variables define the compiler command and pass/fail/error codes.

## Control Flow
The script arms a timer that signals the process group after ten seconds. If the compiler is still running, the trap reports a hang, kills `cc1`, and returns `REG_FAIL`; if the compiler finishes first, the timer is killed and the script classifies success, missing-file errors, segfaults, or other unexpected failures.

## Dependencies
Requires shell job control, `sleep`, `kill`, and `pkill`, plus a compiler invocation that runs in the foreground.

## Integration Points
Used for regression hunts involving nonterminating compiler behavior, where the binary search must distinguish normal completion from a hang.

## Risks
The fixed timeout can misclassify legitimately slow compilations as hangs, and `pkill -9 cc1` is blunt and may affect unrelated processes on shared machines.

## Test/Build Signals
The timeout trap, compiler output log, and exit code together define the observable result.
