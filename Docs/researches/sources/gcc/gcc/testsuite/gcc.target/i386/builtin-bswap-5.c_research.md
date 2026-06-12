# Research: sources/gcc/gcc/testsuite/gcc.target/i386/builtin-bswap-5.c

## Purpose
This file is a compile-only GCC i386 testsuite case that exercises code-generation check for `call`. Its main success criterion is that the emitted assembly or dump output matches the embedded DejaGnu expectations.

## Important APIs/Data Structures
Functions defined here: `foo`. Key builtins/intrinsics: `__builtin_bswap128` and `__uint128_t`.

## Control Flow
The file flows through `foo`. For compile-only cases, the C body exists mainly to steer GCC toward a particular lowering; the harness then inspects assembler or dump output rather than executing the code.

## Dependencies
Target availability depends on effective-target checks: `int128`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. The backend-facing integration point is the expected mnemonic or dump pattern embedded in the final scan directives, which couple this test directly to GCC output formatting and instruction selection.

## Risks
The main brittleness is output coupling: small backend scheduling, register-allocation, or pretty-print changes can break the regex checks without changing semantics. Runtime coverage is feature-dependent, so unsupported hosts effectively skip the behavioral path and can hide regressions until suitable hardware is used.

## Test/Build Signals
Mode: `compile`. Execution/availability gates: `int128`. Final validation hooks include `{ scan-assembler-not "call"`.
