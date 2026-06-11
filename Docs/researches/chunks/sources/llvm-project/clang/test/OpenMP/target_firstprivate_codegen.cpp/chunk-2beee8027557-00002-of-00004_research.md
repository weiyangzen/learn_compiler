## `sources/llvm-project/clang/test/OpenMP/target_firstprivate_codegen.cpp`

This chunk is a dense LLVM IR `FileCheck` expectation block for Clang OpenMP `target firstprivate` code generation. It validates host-side offload setup and outlined device/target-region functions for both 64-bit and 32-bit ABI shapes, plus typed-pointer and opaque-pointer IR variants.

Important visible symbols include `_Z3fooiPd`, `_Z3bariPd`, `_ZN2S12r1Ei`, `_ZL7fstatici`, `_Z9ftemplateIiET_i`, and multiple outlined offload functions named like `__omp_offloading_..._l63`, `_l70`, `_l111`, `_l128`, `_l142`, and `_l167`. The expected IR checks firstprivate handling for scalars, pointers, globals, arrays, VLAs, class/member state, static functions, and function templates. `S1::r1` additionally checks `this`/member access and VLA dimension forwarding.

The test depends on LLVM IR constructs and OpenMP runtime ABI details: `llvm.stacksave`, `llvm.stackrestore`, `llvm.memcpy`, `__tgt_target_kernel`, `__tgt_register_requires`, `%struct.__tgt_kernel_arguments`, `ident_t`, `.offload_sizes.*`, `.offload_maptypes.*`, and generated `.region_id` symbols. It also encodes ABI-sensitive details such as pointer width, alignment, `i32` vs `i64` VLA dimensions, and struct sizes/dereferenceability.

Integration-wise, this is a regression test for Clang’s OpenMP codegen pipeline. It locks down how firstprivate variables are lowered into offload base pointer arrays, pointer arrays, mapper arrays, sizes arrays, and fallback host calls when `__tgt_target_kernel` fails. The `TCHECK*` blocks focus on target outlined function bodies, while `CHECK*` blocks include host setup and fallback paths. The later `CHECK0` block shows opaque-pointer IR expectations using `ptr` and different offload argument counts.

Main risks are brittleness and ABI sensitivity. Small legitimate changes in LLVM IR spelling, opaque-pointer lowering, struct layout, alignment, kernel argument packing, or OpenMP runtime ABI fields can require large updates. The checks are also highly order-sensitive due to extensive `-NEXT` usage, so unrelated codegen cleanups may break the test.

Study notes: scalar firstprivate values are often widened or packed into pointer-width storage before offload; arrays and structs are copied into private local storage with `memcpy`; VLAs pass both extents and data pointers with runtime-computed byte sizes; fallback calls mirror the outlined region signatures. Compare the 64-bit, 32-bit, and opaque-pointer blocks before changing OpenMP firstprivate lowering.
