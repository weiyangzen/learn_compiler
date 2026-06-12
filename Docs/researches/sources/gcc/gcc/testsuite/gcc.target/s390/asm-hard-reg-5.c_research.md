# Research: sources/gcc/gcc/testsuite/gcc.target/s390/asm-hard-reg-5.c

## Purpose
This runtime s390 testsuite file exercises s390 hard-register inline-asm constraints by executing
compiled code and relying on explicit result checks or abort paths.

## Important APIs/Data Structures
The file is minimal; its main 'API' surface is the DejaGnu directive block and any target-specific
assembly patterns it requests.

## Control Flow
Execution reaches the testcase through normal function entry, and correctness is signaled by
returning successfully or by aborting on mismatch.

## Dependencies
Includes: "asm-hard-reg-longdouble.h". Locally shared test dependencies resolve to
sources/gcc/gcc/testsuite/gcc.target/s390/asm-hard-reg-longdouble.h. Build-time gating comes from
directives such as { dg-options "-O2 -march=z14 -mzarch" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source. Shared local includes tie it to companion testcase
assets: sources/gcc/gcc/testsuite/gcc.target/s390/asm-hard-reg-longdouble.h.

## Risks
Runtime coverage is stronger semantically, but it can still hide alternate wrong-code paths if
inputs are narrow or constant.

## Test/Build Signals
DejaGnu directives present: { dg-do run { target lp64 } }; { dg-options "-O2 -march=z14 -mzarch" }.
Shared helper coverage is pulled in via sources/gcc/gcc/testsuite/gcc.target/s390/asm-hard-reg-
longdouble.h.
