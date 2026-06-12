# Research: sources/gcc/gcc/testsuite/gcc.target/s390/call-z10-pic-nodatarel.c

## Purpose
This compile-only s390 test focuses on s390 call sequence and symbol reference lowering and uses
testsuite directives to verify backend behavior instead of program output. The observed checks
concentrate on emitted or forbidden patterns such as target lp64.

## Important APIs/Data Structures
The file is minimal; its main 'API' surface is the DejaGnu directive block and any target-specific
assembly patterns it requests.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector.

## Dependencies
Includes: "call.h". Locally shared test dependencies resolve to
sources/gcc/gcc/testsuite/gcc.target/s390/call.h. Build-time gating comes from directives such as {
dg-options "-O3 -march=z10 -mzarch -fPIC -mno-pic-data-is-text-relative" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source. It also integrates with post-compilation assembler
scanning, where patterns like target lp64 serve as the observable contract. Shared local includes
tie it to companion testcase assets: sources/gcc/gcc/testsuite/gcc.target/s390/call.h.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-O3 -march=z10 -mzarch -fPIC -mno-pic-
data-is-text-relative" }; { dg-final { scan-assembler {brasl\t%r\d+,foo@PLT\n} } }; { dg-final {
scan-assembler {lgrl\t%r2,foo@GOTENT\n} { target lp64 } } }; { dg-final { scan-assembler
{lrl\t%r2,foo@GOTENT\n} { target { ! lp64 } } } }; { dg-final { scan-assembler
{brasl\t%r\d+,foostatic@PLT\n} } }; { dg-final { scan-assembler {larl\t%r2,foostatic\n} } }; { dg-
final { scan-assembler {brasl\t%r\d+,fooweak@PLT\n} } }. Shared helper coverage is pulled in via
sources/gcc/gcc/testsuite/gcc.target/s390/call.h.
