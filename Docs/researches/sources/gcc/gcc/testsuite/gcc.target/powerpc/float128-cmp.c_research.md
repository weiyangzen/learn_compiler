# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/float128-cmp.c

## Purpose
This file is a GCC testsuite runtime testcase named `float128-cmp.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `run target powerpc*-*-linux*` case, and the embedded directives define what counts as success. It covers IEEE 128-bit floating-point support on PowerPC, including ABI, instruction selection, builtins, library interop, and runtime semantics across software and hardware-enabled variants. The visible callable surface is check, main. Scenario-shaping compiler options include -mvsx -O2.

## Important APIs/data structures
- Function definitions in the file: check, main.
- External symbols referenced or redeclared: check.
- File-scope objects or declarations participating in the test: i_un.
- Target-facing builtin or intrinsic entry points: __builtin_nanq, __builtin_nansq, __builtin_nan, __builtin_nans, __builtin_isless, __builtin_islessequal, __builtin_isgreater, __builtin_isgreaterequal, __builtin_islessgreater, __builtin_isunordered.
- GCC attributes that influence semantics or optimization: __noinline__.

## Control flow
- Execution flows through `main` or small runtime helpers, prepares representative inputs, and uses `abort` or `__builtin_abort` to turn mismatches into hard test failures.
- Observable flow-shaping constructs in the raw source include 12 `if` condition(s), 1 `return` site(s).
- Named function entry points participating directly in this flow are check, main.

## Dependencies
- DejaGnu action and target gating come from `dg-do run target powerpc*-*-linux*` with effective-target requirements ppc_float128_sw.
- In-source compiler-option dependencies: -mvsx -O2.
- Source-level include dependencies: <stddef.h>, <stdlib.h>.
- Local macro definitions that shape the testcase: TYPE, NAN, SNAN.
- Attribute parsing or optimization decisions depend on GCC honoring: __noinline__.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Source calls to __builtin_nanq, __builtin_nansq, __builtin_nan, __builtin_nans, __builtin_isless, __builtin_islessequal, __builtin_isgreater, __builtin_isgreaterequal, __builtin_islessgreater, __builtin_isunordered bridge front-end overload resolution to PowerPC builtin expansion and machine description patterns.
- GCC attribute or pragma processing participates directly in the contract via __noinline__.
- The float128 family also integrates with PowerPC ABI conventions, libgcc/libm support, and hardware-vs-software target feature gating, so the tests sit across front end, middle end, and backend boundaries.

## Risks
- Runtime coverage is narrow and hand-picked; the test proves the listed values or loops, not the full numeric, aliasing, or ABI surface of the targeted feature.
- Float128 behavior is highly configuration-sensitive across software emulation, hardware support, and `long double` mode, so target-gating mistakes can produce false confidence or false failures.

## Test/build signals
- Primary harness mode: `dg-do run target powerpc*-*-linux*`.
- In-source build options: -mvsx -O2.
- Effective-target gating: ppc_float128_sw.
- The main success signal is successful compilation, assembly, linking, or execution under the requested target/options, with little extra post-processing in the harness.
