# Research: sources/gcc/gcc/config/linux-protos.h

## Purpose
This header declares the Linux-target helper functions that implement runtime capability and policy decisions shared by multiple Linux-family backends and front ends.

## Important APIs/Data Structures
It declares `linux_has_ifunc_p`, `linux_libc_has_function`, `linux_libm_function_max_error`, and `linux_fortify_source_default_level`. These functions cover ifunc capability, libc function availability, libm error modeling, and default `_FORTIFY_SOURCE` level selection.

## Control Flow
The file itself has no logic, but it defines the stable interface that Linux config headers and implementation files use when selecting hooks. For example, `linux.h` binds target hook macros to these functions, and `linux.cc` provides several of the implementations.

## Dependencies
It depends on GCC types such as `enum function_class`, `tree`, and `machine_mode`, so it is included only in backend contexts that already have core GCC type definitions visible. It is paired directly with Linux target implementation files.

## Integration Points
This header bridges declarative config (`linux.h`) and code (`linux.cc`). Through it, runtime-library and fortify policy decisions become callable target hooks instead of ad hoc macros.

## Risks
The main risk is declaration drift against the implementation or target hook expectations. Because these helpers sit in cross-file boundaries, signature mismatches can block builds quickly.

## Test/Build Signals
Backend compilation is the immediate signal. Functional signals are target tests that exercise C99/libm availability queries, ifunc-dependent optimizations, and the default fortify level exposed by Linux glibc versions.
