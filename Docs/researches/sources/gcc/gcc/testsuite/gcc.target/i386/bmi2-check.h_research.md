# Research: sources/gcc/gcc/testsuite/gcc.target/i386/bmi2-check.h

## Purpose
This file is a target-specific GCC i386 testsuite case that exercises target-specific compiler test. The substantive entry points are `do_test`, `main`, and `if`.

## Important APIs/Data Structures
Functions defined here: `do_test`, `main`, and `if`. Key builtins/intrinsics: `__attribute__`, `__get_cpuid_count`, and `bit_BMI2`.

## Control Flow
The file flows through `do_test`, `main`, and `if`. `main` drives the assertions directly and aborts or exits based on the observed behavior. The actual validation lives in `do_test`, which is typically reached through a helper harness or target gate. CPU-feature-gated runners probe CPUID first and skip execution on unsupported hosts, which keeps runtime coverage conditional on the local machine.

## Dependencies
Direct includes: `stdio.h`, `stdlib.h`, and `cpuid.h`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. Helper headers such as `stdio.h`, `stdlib.h`, and `cpuid.h` provide target gating, CPUID probes, or common support code used by multiple neighboring tests.

## Risks
Runtime coverage is feature-dependent, so unsupported hosts effectively skip the behavioral path and can hide regressions until suitable hardware is used.

## Test/Build Signals
The file carries only minimal explicit harness metadata, so success comes from compiling or running it under the surrounding testsuite defaults.
