# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/avx512fp16/avx512fp16-check.h

## Purpose
This header gates the `AVX512FP16 base` runtime ABI tests so they only execute when the host CPU and OS expose the required instruction-set and extended-state support. It prevents false failures on machines that can build the tests but cannot legally run them.

## Important APIs/Data Structures
Important entry points/macros are `check_osxsave`, `avx512fp16_os_support`, `main`, `XCR_XFEATURE_ENABLED_MASK`, `XSTATE_FP`, `XSTATE_SSE`, `XSTATE_YMM`, `XSTATE_OPMASK`, `XSTATE_ZMM`, `XSTATE_HI_ZMM`. The file typically declares the suite-specific test hook (`avx_test`, `avx512f_test`, or `do_test`) and wraps CPUID/XCR0 probing around it.

## Control Flow
The generated executable starts in `main`, queries CPUID and sometimes XCR0 state, decides whether the required ISA and OS context-management bits are present, and either runs the sub-suite or exits quietly. The fp16 parameter headers further specialize that decision by defining the exact XSTATE mask needed for XMM-, YMM-, or ZMM-based variants before including the common checker.

## Dependencies
Dependencies include <stdlib.h>, <cpuid.h>, the architecture-specific builtin helpers such as `__get_cpuid`/`__cpuid_count`, and the local test hook implemented in the matching `test_*` source. fp16 variants also depend on XSTATE mask macros and OSXSAVE behavior.

## Integration Points
These headers are included directly by each runtime ABI test and provide the `main` function that dispatches into the per-file logic. They therefore connect host capability detection with the actual argument/return-value validation code.

## Risks
Capability checks can age poorly as instruction-set requirements evolve or as operating systems change how they advertise state management. There is also a risk of false skips or false passes if the mask definitions stop matching the register width actually exercised by the test.

## Test/Build Signals
The key signal is whether the executable reaches the suite hook or returns/skips early. Build-time markers are the CPUID/XSTATE constants and the presence of a `main` function or specialized include wrapper in the header itself.
