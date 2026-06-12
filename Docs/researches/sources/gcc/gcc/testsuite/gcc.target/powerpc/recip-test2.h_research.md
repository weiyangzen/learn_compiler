# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/recip-test2.h

## Purpose
Included file to common source float/double checking The following macros should be defined: TYPE -- floating point type NAME -- convert a name to include the type UNS_TYPE -- type to hold TYPE as an unsigned number EXP_SIZE -- size in bits of the exponent MAN_SIZE -- size in bits of the mantissa UNS_ABS -- absolute value for UNS_TYPE FABS -- absolute value function for TYPE FMAX -- maximum function for TYPE FMIN -- minimum function for TYPE SQRT -- square root function for TYPE RMIN -- minimum random number to generate RMAX -- maximum random number to generate ASMDIV -- assembler instruction to do divide ASMSQRT -- assembler instruction to do square root BDIV -- # of bits of inaccuracy to allow for division BRSQRT -- # of bits of inaccuracy to allow for 1/sqrt INIT_DIV -- Initial values to test 1/x against INIT_RSQRT -- Initial values to test 1/sqrt(x) against This file participates in the reciprocal-estimate accuracy suite, where templates are specialized for float and double data sets.

## Important APIs/Data Structures
The file is macroized around helper names such as union, div_input, rsqrt_input, div_expected, div_output, rsqrt_expected, rsqrt_output, crack, math_diff_0, math_diff, and 13 more, which are instantiated after macro substitution rather than written as plain function identifiers. Builtin surface: __builtin_isinf, __builtin_isnan, __builtin_isnormal. Type or vector aliases appear in 1 typedef declaration(s), shaping the exact operand modes under test. Preprocessor controls include DIV_SIZE, RSQRT_SIZE.

## Control Flow
Most control flow is produced by macroized helper templates such as union, div_input, rsqrt_input, div_expected, div_output, rsqrt_expected, rsqrt_output, crack, and 15 more, so the backend sees many related function bodies generated from one shared pattern. The file contains 9 explicit loop construct(s), which signals repeated data-path processing such as vector walks, reciprocal checks, or exhaustive pattern instantiation.

## Dependencies
Harness dependencies: No explicit DejaGNU directives parsed from the file-local comments..

## Integration Points
This header integrates into the listed test slice by being included from sources/gcc/gcc/testsuite/gcc.target/powerpc/recip-test.h.

## Risks
The main risk is narrow backend coupling: the file locks in one regression shape, so feature gating or lowering changes may require coordinated test updates.

## Test/Build Signals
Build/test signals come from these directives: No explicit DejaGNU directives parsed from the file-local comments.. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

