## `sources/llvm-project/clang/lib/Headers/opencl-c.h`

This chunk is the beginning of Clang’s OpenCL C builtin function header. It exposes declarations for OpenCL C language builtins, relying on Clang attributes and OpenCL feature macros so user kernels can type-check calls to standard conversion builtins without providing implementations in source.

Purpose:
- Includes `opencl-c-base.h`, which is expected to provide OpenCL scalar/vector typedefs such as `uchar`, `uint`, `float4`, `double16`, version macros, and extension symbols.
- Defines header guard `_OPENCL_H_`.
- Enables or declares selected OpenCL extensions based on language/profile macros:
  - Defines `cl_khr_depth_images` when `__opencl_c_images` is present.
  - Enables `cl_khr_3d_image_writes` for pre-OpenCL 2.0 when available.
  - Emits a begin/end pragma pair for `cl_intel_planar_yuv` under OpenCL C++ or OpenCL C 1.2+ when targeting SPIR/SPIR-V.
- Defines helper attribute macros:
  - `__ovld` = `__attribute__((overloadable))`
  - `__conv` = `__attribute__((convergent))`
  - `__purefn` = `__attribute__((pure))`
  - `__cnfn` = `__attribute__((const))`

Important symbols and patterns:
- The dominant content is explicit conversion builtin declarations from OpenCL C section 6.2.3.
- Functions follow the schema `convert_<dest>[N][_sat][_round](source[N])`.
- Visible destination types include scalar and vector forms of:
  - `char`, `uchar`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`, `float`
  - vector widths `2`, `3`, `4`, `8`, `16`
- Rounding suffixes visible:
  - `_rte`: round to nearest even
  - `_rtz`: round toward zero
  - `_rtp`: round toward positive infinity
  - `_rtn`: round toward negative infinity
- Saturating integer conversions use `_sat` and combinations such as `_sat_rte`.
- Floating-point destination conversions do not use `_sat` in the visible non-double section, matching the OpenCL conversion naming model.
- Double conversions are gated under `#ifdef cl_khr_fp64` and begin with `#pragma OPENCL EXTENSION cl_khr_fp64 : enable`.

Dependencies and integration role:
- This header is part of Clang’s resource headers for compiling OpenCL C/C++ kernels.
- It depends on Clang-specific overload resolution support via `overloadable`.
- It depends on OpenCL target/language predefined macros such as `__OPENCL_C_VERSION__`, `__OPENCL_CPP_VERSION__`, `__SPIR__`, `__SPIRV__`, `CL_VERSION_1_2`, and `CL_VERSION_2_0`.
- The declarations let Sema resolve overloaded builtin conversions by argument type and vector width, while later compiler lowering/runtime builtin handling must provide actual semantics.

Risks:
- The file is highly repetitive and mechanically structured; omissions or mismatched signatures can silently break overload availability for a specific type/width/rounding combination.
- Extension guards are ABI/language-surface sensitive: exposing `double` overloads without `cl_khr_fp64` would make unsupported programs type-check, while hiding them incorrectly would reject valid kernels.
- Attribute correctness matters. `__cnfn` marks conversions as const-like, enabling optimizer assumptions that they depend only on arguments.
- The chunk ends mid-declaration at `convert_double8_rtp(doub`, so the double-vector overload set is incomplete in this view.

Study notes:
- Treat this as declaration surface, not implementation.
- Useful way to read it: destination type outer loop, source type inner loop, then vector width repetition.
- Check generated/header consistency by looking for complete Cartesian coverage across scalar/vector widths and supported source types.
- When modifying, preserve extension gating and overloadable attributes; small signature drift can affect OpenCL source compatibility.
