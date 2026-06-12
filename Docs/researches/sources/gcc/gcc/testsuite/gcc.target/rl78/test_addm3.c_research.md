# Research: sources/gcc/gcc/testsuite/gcc.target/rl78/test_addm3.c

## Purpose
This compile-only RL78 test focuses on RL78 arithmetic expander coverage and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as testglobal, testglobal2, testptr, testptr2.

## Important APIs/Data Structures
Defined functions: testglobal, testglobal2, testptr, testptr2. Preprocessor helpers/macros: ADD,
ADDIMM, ADDFAR. File-scope state or declarations include char aqi1, aqi2, int ahi1, ahi2, long asi1,
asi2, long long adi1, adi2.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 4 function(s), with prominent entry points
testglobal, testglobal2, testptr, testptr2. Return statements appear 2 time(s), which is typical for
concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RL78 backend and relies on target
command-line options embedded in the source.

## Risks
Compile-only coverage can miss runtime miscompiles or ABI breakage if assembly shape still matches
the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-options "" }.
