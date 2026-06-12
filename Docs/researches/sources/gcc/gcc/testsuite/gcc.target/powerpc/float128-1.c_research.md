# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/float128-1.c

## Purpose
This file is a GCC testsuite runtime testcase named `float128-1.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `run target powerpc*-*-linux*` case, and the embedded directives define what counts as success. It covers IEEE 128-bit floating-point support on PowerPC, including ABI, instruction selection, builtins, library interop, and runtime semantics across software and hardware-enabled variants. The visible callable surface is pass_through, print_f128, do_test, main. Scenario-shaping compiler options include -mvsx -O2.

## Important APIs/data structures
- Function definitions in the file: pass_through, print_f128, do_test, main.
- User-defined data structures and aliases: structs ieee128.
- Target-facing builtin or intrinsic entry points: __builtin_abort, __float128.
- GCC attributes that influence semantics or optimization: __noinline__.

## Control flow
- Execution flows through `main` or small runtime helpers, prepares representative inputs, and uses `abort` or `__builtin_abort` to turn mismatches into hard test failures.
- Observable flow-shaping constructs in the raw source include 1 `if` condition(s), 2 `return` site(s).
- Named function entry points participating directly in this flow are pass_through, print_f128, do_test, main.

## Dependencies
- DejaGnu action and target gating come from `dg-do run target powerpc*-*-linux*` with effective-target requirements ppc_float128_sw, vsx_hw.
- In-source compiler-option dependencies: -mvsx -O2.
- Source-level include dependencies: <stdio.h>, <stddef.h>, <stdint.h>, <inttypes.h>.
- Attribute parsing or optimization decisions depend on GCC honoring: __noinline__.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Source calls to __builtin_abort, __float128 bridge front-end overload resolution to PowerPC builtin expansion and machine description patterns.
- GCC attribute or pragma processing participates directly in the contract via __noinline__.
- The float128 family also integrates with PowerPC ABI conventions, libgcc/libm support, and hardware-vs-software target feature gating, so the tests sit across front end, middle end, and backend boundaries.

## Risks
- Runtime coverage is narrow and hand-picked; the test proves the listed values or loops, not the full numeric, aliasing, or ABI surface of the targeted feature.
- Float128 behavior is highly configuration-sensitive across software emulation, hardware support, and `long double` mode, so target-gating mistakes can produce false confidence or false failures.

## Test/build signals
- Primary harness mode: `dg-do run target powerpc*-*-linux*`.
- In-source build options: -mvsx -O2.
- Effective-target gating: ppc_float128_sw, vsx_hw.
- The main success signal is successful compilation, assembly, linking, or execution under the requested target/options, with little extra post-processing in the harness.
