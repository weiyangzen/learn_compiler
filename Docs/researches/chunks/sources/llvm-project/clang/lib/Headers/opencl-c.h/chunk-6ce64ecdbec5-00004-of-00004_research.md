## `sources/llvm-project/clang/lib/Headers/opencl-c.h`

This chunk is the tail of Clang’s OpenCL C builtin header. It declares OpenCL subgroup, vendor extension, bit operation, dot product, clock, and media builtins exposed to OpenCL source when the relevant feature/extension macros are enabled. It is declaration-only: no implementations are present here.

Important symbols and groups:

- Subgroup core builtins: `get_sub_group_id`, `get_sub_group_local_id`, `sub_group_barrier`, `sub_group_all/any`, `sub_group_broadcast`, `sub_group_reduce_*`, and inclusive/exclusive scans over scalar integer, `float`, and conditionally `half`/`double`.
- Extension-gated subgroup APIs:
  - `cl_khr_subgroup_extended_types`: vector broadcasts plus smaller integer reductions/scans.
  - `cl_khr_subgroup_non_uniform_vote`: `sub_group_elect`, non-uniform vote/all-equal.
  - `cl_khr_subgroup_ballot`: non-uniform broadcast, ballot masks, bit extraction/count/scans, `get_sub_group_*_mask`.
  - `cl_khr_subgroup_non_uniform_arithmetic`: non-uniform arithmetic, bitwise, and logical reductions/scans.
  - `cl_khr_subgroup_shuffle`, `_relative`, `_clustered_reduce`, `_rotate`: lane movement and clustered subgroup operations.
- Bit and dot-product extensions:
  - `cl_khr_extended_bit_ops`: `bitfield_insert`, signed/unsigned extract, `bit_reverse` across scalar/vector integer types.
  - `__opencl_c_integer_dot_product_input_4x8bit` and packed variant: `dot`, `dot_acc_sat`, and packed 4x8 operations.
  - ARM integer dot-product extension entry points: `arm_dot`, `arm_dot_acc`, `arm_dot_acc_sat`.
- Kernel clock extension: `clock_read_device`, `clock_read_work_group`, `clock_read_sub_group` and `*_hilo_*` variants gated by scope feature macros.
- Intel extensions:
  - `cl_intel_subgroups`: Intel subgroup shuffles, block reads/writes, image/global memory variants, and optional prefetch.
  - `cl_intel_subgroups_short/char/long`: typed subgroup broadcast/shuffle/reduce/scan and block IO for `short`, `char`, `long` families.
  - `cl_intel_subgroup_local_block_io`: local-memory block IO overloads.
  - `cl_intel_split_work_group_barrier`: split arrive/wait work-group barriers, with `memory_scope` overloads for OpenCL C 2.0+.
  - `cl_intel_device_side_avc_motion_estimation`: large AVC motion estimation API surface, wrapped in `#pragma OPENCL EXTENSION ... : begin/end`; includes MCE, IME, REF, SIC payload/result manipulation, image evaluation calls, wrappers, and type conversions.
  - `cl_intel_bfloat16_conversions`: bfloat16 packed-as-`ushort` conversion functions.
- AMD extensions:
  - `cl_amd_media_ops`: bitalign/bytealign/lerp/pack/SAD/unpack media ops.
  - `cl_amd_media_ops2`: bitfield, min/max/median3, and SAD-family operations.
- Cleanup at the end disables extensions with `#pragma OPENCL EXTENSION all : disable` and undefines internal helper macros `__opencl_c_named_address_space_builtins`, `__cnfn`, and `__ovld`.

Dependencies and configuration are almost entirely preprocessor-driven. Availability depends on OpenCL version macros such as `__OPENCL_C_VERSION__`, `CL_VERSION_2_0`, C++ OpenCL macro `__OPENCL_CPP_VERSION__`, feature macros like `__opencl_c_images`, `__opencl_c_read_write_images`, `__opencl_c_kernel_clock_scope_*`, and extension macros such as `cl_khr_fp16`, `cl_khr_fp64`, `cl_intel_subgroups`, and AMD/ARM extension flags. The declarations also depend on OpenCL scalar/vector types, image types, `sampler_t`, `memory_scope`, and Intel AVC opaque payload/result types defined earlier in the header.

Integration role: this file is a compiler-facing ABI/API surface for OpenCL source parsing and overload resolution. The repeated `__ovld` overload marker and `__conv`/`__cnfn` attributes communicate builtin behavior to Clang while preserving OpenCL’s overloaded builtin model across scalar and vector types. Backend lowering is not visible in this chunk, but these declarations define what user kernels may legally call under each extension configuration.

Risks and study notes:

- The overload matrix is large and manually repetitive; missing one type/width under an extension can create user-visible compile failures.
- Macro gating is the central correctness concern. A declaration exposed under the wrong feature macro could make Clang accept source that a target/device extension set does not support.
- Image overloads are carefully separated between `read_only`, `write_only`, and `read_write` image capabilities; changing guards could affect OpenCL version/profile compatibility.
- Some Intel AVC functions require image support; their non-image payload/result helpers remain visible inside the AVC extension block.
- The final `#pragma OPENCL EXTENSION all : disable` and macro undefines matter because this header enables extension-specific regions and uses internal helper attributes; leaking those states would affect subsequent user code.
