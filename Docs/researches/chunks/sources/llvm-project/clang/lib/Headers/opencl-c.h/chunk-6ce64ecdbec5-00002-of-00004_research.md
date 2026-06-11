## `sources/llvm-project/clang/lib/Headers/opencl-c.h` Chunk Notes

**Purpose:** This chunk is a large declaration-only portion of Clang’s OpenCL C builtin header. It exposes OpenCL builtins for type conversion, work-item queries, math, integer operations, common/geometric/relational functions, and vector load/store helpers. The header lets OpenCL C source type-check calls to standardized builtins without providing implementations here.

**Important symbols and configuration:**
- Uses OpenCL builtin attributes/macros visible as `__ovld`, `__cnfn`, and `__purefn`, marking overloaded builtins, constant-style functions, and pure load helpers.
- Extension gates:
  - `cl_khr_fp16` enables `half`, `halfN`, half conversion, half math, and half load/store declarations.
  - `cl_khr_fp64` enables `double`, `doubleN`, double math/conversion/load/store declarations.
- Version/feature gates:
  - `__OPENCL_C_VERSION__ >= CL_VERSION_2_0` or `__OPENCL_CPP_VERSION__` enables functions like `get_enqueued_local_size`, linear IDs, and `ctz`.
  - `__OPENCL_C_VERSION__ >= CL_VERSION_1_2` or C++ enables `popcount`.
  - `__opencl_c_generic_address_space` declares generic pointer overloads.
  - `__opencl_c_named_address_space_builtins` declares explicit `__global`, `__local`, and `__private` pointer overloads.

**Major API groups visible:**
- Conversion builtins: many `convert_*`, `convert_*_rte/_rtp/_rtn/_rtz`, and saturated variants, especially for `half` and `double` interop.
- Work-item builtins: `get_work_dim`, `get_global_size`, `get_global_id`, `get_local_size`, `get_local_id`, `get_num_groups`, `get_group_id`, `get_global_offset`.
- Math builtins: `acos`, `asin`, `atan`, `cos`, `sin`, `exp`, `log`, `sqrt`, `pow`, `fma`, `fract`, `frexp`, `modf`, `remquo`, etc., with scalar and vector overloads.
- Approximate math: `half_*` and `native_*` functions for lower-precision or implementation-defined accuracy/range.
- Integer builtins: `abs`, `abs_diff`, `add_sat`, `hadd`, `rhadd`, `clamp`, `clz`, `ctz`, `mad_hi`, `mad_sat`, `mul_hi`, `rotate`, `sub_sat`, `upsample`, `mad24`, `mul24`.
- Common/geometric/relational builtins: `mix`, `step`, `smoothstep`, `sign`, `cross`, `dot`, `distance`, `length`, `normalize`, comparison predicates, `any`, `all`, `bitselect`, `select`.
- Vector memory builtins: `vloadN`, `vstoreN`, `vload_halfN`, `vstore_halfN`, with overloads by element type and address space.

**Dependencies and integration role:**
- Depends on OpenCL scalar/vector typedefs such as `float4`, `int16`, `half8`, `double2`, and address-space qualifiers already defined earlier in the header or compiler environment.
- Acts as Clang’s source-level ABI contract for OpenCL builtins: overload resolution, feature availability, address-space legality, and builtin signatures are encoded here.
- The compiler/runtime must recognize or lower these names appropriately; this file only declares signatures.

**Risks and gotchas:**
- The declarations are highly repetitive; missing one vector width, rounding mode, address space, or extension guard can cause user-visible type-checking gaps.
- Address-space overloads are sensitive: generic pointer declarations and named-address-space declarations are mutually controlled by feature macros.
- Some functions intentionally have undefined or implementation-defined behavior documented in comments, e.g. `clamp` when min > max, `native_*` accuracy/range, `mul24` out-of-range operands, and fast math edge cases.
- Return comparison types vary by operand width: float vectors return `intN`, double vectors return `longN`, and half vectors return `shortN`.
- This chunk begins and ends mid-file, so surrounding macro definitions and later `vstore_half2_...` declarations are not visible here.
