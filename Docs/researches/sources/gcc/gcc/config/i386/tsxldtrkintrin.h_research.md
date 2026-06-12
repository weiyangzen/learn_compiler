# Research: sources/gcc/gcc/config/i386/tsxldtrkintrin.h

## Purpose
This header exposes the TSX load tracking control intrinsics for GCC's x86 GPR intrinsic family. It gives user code direct access to the instructions that suspend and resume TSX load address tracking.

## Important APIs/Data Structures
The exported APIs are `_xsusldtrk` and `_xresldtrk`, both `void` no-argument intrinsics. Each is a thin wrapper over a matching backend builtin: `__builtin_ia32_xsusldtrk` and `__builtin_ia32_xresldtrk`.

## Control Flow
The file enforces inclusion through `x86gprintrin.h`, conditionally pushes `target("tsxldtrk")` if `__TSXLDTRK__` is absent, defines the wrappers, and then restores the previous target options. There is no runtime branching.

## Dependencies
Dependencies are the x86 GPR umbrella header, the `tsxldtrk` target feature, and backend support for the two TSX load-tracking builtins.

## Integration Points
`sources/gcc/gcc/config/i386/x86gprintrin.h` includes this file. The wrappers integrate directly with backend instruction selection and are intended for low-level synchronization/runtime code that already manages TSX availability.

## Risks
The header is small, but the instructions it exposes affect transactional memory behavior, so misuse can be subtle and workload-dependent. There is also no runtime capability protection; the file only manages compile-time feature enabling.

## Test/Build Signals
The main signals are the `x86gprintrin.h` inclusion guard and the `target("tsxldtrk")` push/pop. Validation depends on backend compile tests and execution tests on hardware or simulators that support the TSX load-tracking extension.
