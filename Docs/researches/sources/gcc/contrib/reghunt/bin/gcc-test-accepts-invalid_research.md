# Research: sources/gcc/contrib/reghunt/bin/gcc-test-accepts-invalid

## Purpose
Implements a `reghunt` predicate for bugs where invalid code should be rejected but is erroneously accepted.

## Important APIs/Data Structures
Consumes `BUGID`, `REG_TEST_COMPILER`, `REG_OPTS`, `REG_TESTCASE`, and the standard `REG_PASS`/`REG_FAIL`/`REG_ERROR` exit-code convention. It logs compiler output to `${BUGID}.${LOGID}.out`.

## Control Flow
The script compiles the testcase. A zero compiler exit means the bug is present and returns `REG_FAIL`; a nonzero exit with an `error` message means the compiler rejected the invalid code and returns `REG_PASS`; missing files or missing diagnostics are treated as unexpected errors.

## Dependencies
Requires a built compiler and testcase path supplied by the surrounding configuration.

## Integration Points
Designed to be plugged into `REG_TEST` for binary-search hunts looking for the revision where invalid-code acceptance appeared or disappeared.

## Risks
It decides purely from compiler exit status and grepping for the literal word `error`, so diagnostic wording changes can misclassify outcomes.

## Test/Build Signals
The generated `.out` log and the script's exit code are the full signal interface to `reg-hunt`.
