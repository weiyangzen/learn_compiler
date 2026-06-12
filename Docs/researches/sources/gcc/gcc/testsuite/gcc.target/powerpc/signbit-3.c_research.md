# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/signbit-3.c

## Purpose
Compile or run test centered on builtin handling, especially __builtin_copysign, __builtin_infq, __builtin_nanq, and 1 more. It is a runnable testsuite case, so success depends on executing the compiled artifact under the encoded target constraints.

## Important APIs/Data Structures
Defined functions: failure, test_signbit_arg, test_signbit_mem, test_signbit_gpr, test_signbit, main. Builtin surface: __builtin_copysign, __builtin_infq, __builtin_nanq, __builtin_signbit. Preprocessor controls include failure. File-scope state includes num_errors.

## Control Flow
Execution flows through `main`, which drives helper routines such as failure, test_signbit_arg, test_signbit_mem, test_signbit_gpr, test_signbit and checks the resulting value, side effect, or diagnostic condition.

## Dependencies
System/header dependencies: stdio.h, stddef.h, stdint.h, inttypes.h, stdlib.h, math.h. Harness dependencies: modes=run; options=-mdejagnu-cpu=power7 -O2 -mfloat128 -lm; requires=ppc_float128_sw.

## Integration Points
Integration is limited to the GCC testsuite harness and the target-specific backend selected by the file-local directives.

## Risks
Runtime validation fails hard via `abort`, so even small semantic drift in folding or instruction selection will surface immediately.

## Test/Build Signals
Build/test signals come from these directives: modes=run; options=-mdejagnu-cpu=power7 -O2 -mfloat128 -lm; requires=ppc_float128_sw. Runtime signal is a clean process exit; failures normally route through `abort`, a nonzero return, or explicit diagnostics before termination.

