# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx2-check.h

## Purpose
Provides the AVX2 runtime harness that probes CPUID and OSXSAVE state before dispatching a file-local `avx2_test` body.

## Important APIs/Data Structures
Defined functions: do_test, check_osxsave, main. File-scope data used by the test: static int, unsigned int eax, ebx, ecx, edx, int, return 0.

## Control Flow
`main` queries CPUID leaf 7 and the OSXSAVE bit, calls `avx_os_support()`, and only then dispatches `do_test()` to the file-local `avx2_test()` implementation. If the platform lacks AVX2 or OS support, the harness returns success after printing `SKIPPED` only in `DEBUG` builds.

## Dependencies
Headers or reused sources: stdlib.h, cpuid.h, m256-check.h, avx-os-support.h.

## Integration Points
Other AVX2 runtime tests integrate with this header by defining `avx2_test()` locally and including `avx2-check.h` to obtain the common `main`/CPUID gate.

## Risks
The main risk is regression drift between the expected narrow code pattern in the file and the backend implementation GCC currently chooses.

## Test/Build Signals
No explicit DejaGNU directives were found in the file body.
