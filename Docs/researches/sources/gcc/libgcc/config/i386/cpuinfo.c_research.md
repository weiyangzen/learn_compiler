# Research: sources/gcc/libgcc/config/i386/cpuinfo.c

## Purpose
Initializes the exported x86 CPU model and feature arrays used by GCC builtins and dispatch code. It wraps shared i386 CPU-detection logic in a constructor so feature state is available before most user constructors run.

## Important APIs/Data Structures
- `__cpu_model` is the ABI-stable exported CPU model object.
- `__cpu_features2` stores extended feature words beyond the older ABI payload.
- `__cpu_indicator_init` is both a callable function and a constructor that runs the shared detector.

## Control Flow
The constructor builds a temporary extended model object, delegates the real CPUID decoding to shared support code, and stores the results in the exported objects. Shared ELF builds then publish versioned exports for the function and data symbols.

## Dependencies
Depends on `cpuid.h`, shared i386 CPU-info helpers, constructor support, and target feature headers.

## Integration Points
This source backs `__builtin_cpu_supports`-style runtime dispatch and must also be callable explicitly from ifunc resolvers that run before constructors.

## Risks
ABI stability around `__cpu_model` size is the key risk, along with any path that uses the data before initialization.

## Test/Build Signals
Build signal is symbol export and constructor emission. Runtime signal is correct feature detection across varied x86 CPUs and early-init contexts.
