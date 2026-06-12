# Research: sources/gcc/gcc/config/i386/i386-jit.cc

## Purpose
This file implements the x86 target hook used by GCC’s JIT front end to register CPU-target metadata and target-dependent scalar/float types. Its job is to expose host-appropriate architecture information and supported JIT-visible types to libgccjit on x86 (`ix86_jit_register_target_info` at lines 42-83).

## Important APIs/Data Structures
- `ix86_jit_register_target_info` is the sole exported routine and is wired into the JIT hook layer by `i386-jit.h`.
- `x86_bits` is a small compile-time global that selects `"64"` or `"32"` from `TARGET_64BIT_DEFAULT` and is passed to host CPU detection.
- Host CPU detection uses `host_detect_local_cpu` when not building under `CROSS_DIRECTORY_STRUCTURE`, then parses the returned `-march=...` fragment and forwards the CPU name to `jit_target_set_arch`.
- Supported target-dependent JIT types are registered with repeated calls to `jit_target_add_supported_target_dependent_type`, guarded by target capabilities and front-end type-node precision checks.
- The included `i386-rust-and-jit.inc` is reused through `#define ADD_TARGET_INFO jit_add_target_info`, indicating a shared metadata table for Rust/JIT-facing target information.

## Control Flow
- On native builds, the function asks host detection for a local CPU string using `"arch"` plus `"32"` or `"64"`.
- If detection succeeds, it parses out the CPU name from a `-march=` argument and stores that architecture string in JIT target metadata.
- It then conditionally registers `__int128` support if `targetm.scalar_mode_supported_p (TImode)` succeeds.
- It conditionally registers float16/32/64/128 target-dependent JIT types only when the corresponding type node exists and has the expected precision.
- Finally, it expands `i386-rust-and-jit.inc` under a JIT-specific macro to add the remaining target info entries.

## Dependencies
- Depends on JIT-specific headers: `tm_jit.h`, `jit/jit-target.h`, and `jit/jit-target-def.h`.
- Uses the generic target hook table `targetm`, front-end type nodes like `float16_type_node`, and GCC tree precision helpers such as `TYPE_PRECISION`.
- Native CPU detection depends on `host_detect_local_cpu`, which is unavailable in cross-directory builds and is therefore conditionally excluded.
- Uses C++ `std::string` parsing and manual lifetime management for the CPU-detection result.

## Integration Points
- Bound into the target hook interface through `TARGET_JIT_REGISTER_CPU_TARGET_INFO` in `i386-jit.h`.
- Integrates libgccjit with the existing x86 host-detection pipeline by reusing `host_detect_local_cpu`.
- Shares metadata population with Rust/JIT support through `i386-rust-and-jit.inc`, reducing duplication across language front ends.
- The architecture string and supported-type registrations influence what JIT clients can query and emit for x86 targets.

## Risks
- The `-march=` string parsing assumes a specific output format from `host_detect_local_cpu`. If that format changes, the parsed CPU name could become wrong or empty.
- Native and cross builds diverge: cross builds skip local CPU detection entirely, so JIT behavior differs depending on build layout.
- Type registration depends on both node existence and exact precision matches; a front-end configuration change could silently reduce advertised JIT type support.

## Test/Build Signals
- Build signals include successful linkage against the JIT hook interfaces and the host-detection symbol on native builds.
- Functional tests should cover native JIT target-info registration, especially architecture string capture and conditional type registration for `int128` and extended floats.
- The shared include file is a maintenance signal: failures may come from `i386-rust-and-jit.inc` changes even if this wrapper stays small.
