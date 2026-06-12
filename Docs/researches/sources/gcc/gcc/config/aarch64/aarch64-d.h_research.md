# Research: sources/gcc/gcc/config/aarch64/aarch64-d.h

## Purpose
This header is the AArch64/D front-end glue declaration file. It exposes the AArch64 implementations of the D target hooks and binds them to the generic D hook macros expected by the front end.

## Important APIs/Data Structures
The declared entry points are `aarch64_d_target_versions()` and `aarch64_d_register_target_info()`, both defined in `aarch64-d.cc`. The key integration surface is macro-based: `TARGET_D_CPU_VERSIONS` is defined as `aarch64_d_target_versions`, and `TARGET_D_REGISTER_CPU_TARGET_INFO` is defined as `aarch64_d_register_target_info`.

## Control Flow
There is no runtime logic here. The control effect is preprocessor-time redirection: when GCC assembles the D target hook table for AArch64, these macro definitions cause the hook dispatch layer to call the AArch64 implementations from `aarch64-d.cc`.

## Dependencies
This header depends on being included in a build context where the D front end recognizes `TARGET_D_CPU_VERSIONS` and `TARGET_D_REGISTER_CPU_TARGET_INFO`. It also relies on the corresponding `.cc` file to provide definitions with matching signatures.

## Integration Points
This file sits between the target backend and the D front-end hook framework. Any target configuration that includes this header automatically adopts AArch64-specific D builtin version registration and target-info handler registration.

## Risks
Because the file is almost entirely macros, breakage tends to appear as configuration drift rather than local logic bugs. If the D front end renames or expands hook expectations, this header can become stale while still looking syntactically correct.

## Test/Build Signals
Successful AArch64+D builds show that the declarations and macro hook names are still valid. Runtime semantics depend on the implementation in `aarch64-d.cc`, so front-end tests for builtin versions and target traits are the best signal beyond compilation.
