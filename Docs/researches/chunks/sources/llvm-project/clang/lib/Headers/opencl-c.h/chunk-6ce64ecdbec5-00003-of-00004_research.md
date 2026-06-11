## `sources/llvm-project/clang/lib/Headers/opencl-c.h`

**Purpose:** This chunk declares a large portion of Clang’s OpenCL C builtin surface. It is a header of prototypes and feature-gated overload sets, not implementations. It exposes OpenCL vector memory operations, synchronization, async copies, atomics, shuffle functions, image read/write/query builtins, work-group collectives, pipes, device enqueue helpers, and the start of subgroup declarations.

**Important symbols/configuration:** Most functions are overloaded with `__ovld`; side-effect/optimization attributes include `__purefn`, `__cnfn`, and `__conv`. Feature availability is controlled heavily by macros such as `__OPENCL_C_VERSION__`, `__OPENCL_CPP_VERSION__`, `__opencl_c_generic_address_space`, `__opencl_c_named_address_space_builtins`, `__opencl_c_images`, `__IMAGE_SUPPORT__`, `__opencl_c_read_write_images`, `cl_khr_fp16`, `cl_khr_fp64`, `cl_ext_float_atomics`, `cl_khr_gl_msaa_sharing`, `cl_khr_mipmap_image`, and 64-bit atomic extension macros.

**Major builtin groups visible:**
- Half storage/load APIs: `vstore_half*`, `vloada_half*`, `vstorea_half*`, with rounding variants `_rte`, `_rtz`, `_rtp`, `_rtn`, address-space overloads, and optional double-source overloads under `cl_khr_fp64`.
- Synchronization: `barrier`, `work_group_barrier`, `mem_fence`, `read_mem_fence`, `write_mem_fence`, `get_fence`.
- Async memory movement: `async_work_group_copy`, `async_work_group_strided_copy`, `wait_group_events`, and `prefetch` across scalar/vector integer and float types, plus optional half/double overloads.
- Legacy atomics: `atomic_add/sub/xchg/inc/dec/cmpxchg/min/max/and/or/xor` and extension spelling `atom_*`.
- OpenCL 2.0+ atomics: `atomic_init`, `atomic_work_item_fence`, `atomic_fetch_*`, `atomic_store/load/exchange`, compare-exchange, and atomic flags, including explicit `memory_order`/`memory_scope` forms.
- Floating-point atomics under `cl_ext_float_atomics`, split by fp16/fp32/fp64, local/global, load/store, min/max, and add/sub capability macros.
- Vector permutation: exhaustive `shuffle` and `shuffle2` overloads for integer, float, and optionally double/half vector widths 2/4/8/16.
- Image builtins: `read_image*`, `write_image*`, `get_image_*` queries, sampler and sampler-less forms, depth/MSAA/mipmap/read-write/half-image variants.
- Work-group collectives: `work_group_all/any`, `work_group_broadcast`, reductions, and scans for scalar numeric types.
- Device enqueue scaffolding: `ndrange_*`, event helpers, queue helpers, gated by device-enqueue support.

**Dependencies/integration role:** This header depends on OpenCL scalar/vector types, address-space qualifiers, image types, event types, atomic types, memory order/scope enums, and Clang-specific builtin attributes defined elsewhere in the same header or surrounding OpenCL header machinery. It is integrated into Clang’s OpenCL frontend so user kernels can type-check standard builtins as ordinary declarations while lowering/codegen maps them to compiler/runtime builtins.

**Risks/fragility:** The overload matrix is enormous and easy to desynchronize across address spaces, vector widths, OpenCL versions, and extensions. Small signature mistakes can change overload resolution or expose unavailable builtins. The chunk includes comments documenting undefined behavior for barriers, image sampling, image formats, and async-copy convergence; misuse may compile but still be semantically invalid. There is also visible textual noise/typos in comments, including `barrer` and a trailing `wi` inside an `#endif //...` comment; harmless to preprocessing but worth noticing during maintenance.

**Study notes:** Treat this file as API surface and semantic contract, not implementation. When changing declarations, verify the exact OpenCL version/extension gate, address-space variants, and whether generic-address-space overloads should coexist with named-address-space overloads. For atomics, pay special attention to `memory_order`, `memory_scope`, generic vs `__global`/`__local`, and optional 64-bit or floating-point capabilities. For image builtins, access qualifiers and extension guards are central to correctness.
