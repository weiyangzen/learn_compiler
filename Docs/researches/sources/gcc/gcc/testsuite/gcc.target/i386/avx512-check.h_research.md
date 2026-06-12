# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512-check.h

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512-check.h` is a shared helper header for AVX-512 GCC i386 tests. It centralizes harness code, macros, or templated helpers used by neighboring cases around check.

## Important APIs/Data Structures
- Defined functions: `do_test`, `check_osxsave`, `avx512_runtime_support_p`, `main`.
- Preprocessor macros: `DO_TEST`.
- Builtins or intrinsics under test: `__cpuid`, `__builtin_cpu_supports`.
- GCC attributes that affect semantics or codegen: `noipa,target("no-avx"`.

## Control Flow
This header contributes control flow indirectly by supplying harness entry points such as `main`, feature probes, and a `do_test` dispatcher that companion source files call through when the effective target supports the requested AVX feature.

## Dependencies
Included headers: `<stdlib.h>`, `"cpuid.h"`, `"m512-check.h"`, `"avx512f-os-support.h"`.

## Integration Points
The primary integration point is GCC's i386 backend: builtin expansion, vector type lowering, register allocation, and instruction selection for AVX-512. It also composes with local testsuite helpers such as `"cpuid.h"`, `"m512-check.h"`, `"avx512f-os-support.h"`.

## Risks
Attribute-driven behavior can regress either in parsing or in backend honor of the attribute contract.

## Test/Build Signals
- `dg-do`: `implicit compile`.
- No embedded `dg-final` assertions; the signal is successful compile or run completion.
