# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/safe-indirect-jump-5.c

## Purpose
Compile or run test centered on builtin handling, especially __builtin_abort. It is a runnable testsuite case, so success depends on executing the compiled artifact under the encoded target constraints.

## Important APIs/Data Structures
Defined functions: int, foo, main. Builtin surface: __builtin_abort.

## Control Flow
Execution flows through `main`, which drives helper routines such as int, foo and checks the resulting value, side effect, or diagnostic condition.

## Dependencies
Harness dependencies: modes=run; extra_options=-mno-speculate-indirect-jumps -Wno-pedantic; expected_warnings='-mno-speculate-indirect-jumps' is deprecated.

## Integration Points
Integration is limited to the GCC testsuite harness and the target-specific backend selected by the file-local directives.

## Risks
Diagnostics are part of the expected contract, so frontend wording or option-gating changes can break the test even when code generation is stable.

## Test/Build Signals
Build/test signals come from these directives: modes=run; extra_options=-mno-speculate-indirect-jumps -Wno-pedantic; expected_warnings='-mno-speculate-indirect-jumps' is deprecated. Runtime signal is a clean process exit; failures normally route through `abort`, a nonzero return, or explicit diagnostics before termination.

