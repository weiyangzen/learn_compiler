## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_codegen.cpp`

This chunk is mostly LLVM `FileCheck` expectations for Clang OpenMP code generation, specifically `distribute parallel for simd`-style lowering across host/device and target variants. The visible content validates generated LLVM IR for `main`, template instantiation `_Z5tmainIiET_v`, and OpenMP offloading outlined functions.

Important symbols and generated functions include `main`, `_Z5tmainIiET_v`, offload entry functions named like `__omp_offloading_...__Z5tmainIiET_v_l90`, and nested outlined functions ending in `.omp_outlined` / `.omp_outlined.omp_outlined`. Runtime integration is checked through calls to OpenMP runtime entry points such as `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`, `__kmpc_dispatch_init_4`, `__kmpc_dispatch_next_4`, and `__kmpc_dispatch_deinit`.

The checks cover loop-bound lowering, static and dynamic scheduling paths, final-iteration handling, and SIMD metadata. Repeated `!llvm.access.group` annotations and `!llvm.loop` metadata are central: the test appears to ensure vectorization/access-group metadata is attached consistently to loop loads, stores, branches, and OpenMP runtime calls inside SIMD regions.

The visible IR patterns repeatedly implement `A[i] = B[i] + C[i]` over `0..N-1`, with both integer and double element variants depending on target/check prefix. `CHECK13` appears to cover 64-bit pointer/index behavior using `sext i32 ... to i64` and `align 8`, while `CHECK15` covers 32-bit-style pointer/index behavior using `i32` GEP indices and `align 4`.

Dependencies are Clang’s OpenMP codegen, LLVM IR syntax, FileCheck variable capture syntax, and the OpenMP runtime ABI. The test is brittle by design: it asserts exact instruction order, variable captures, labels, metadata attachment, and runtime call signatures. Small but valid changes in Clang IR emission, opaque pointer handling, alignment rules, OpenMP scheduling lowering, or metadata placement can require broad check updates.

Study notes: treat this as a regression test for codegen shape, not application logic. The most important things to track are which OpenMP runtime calls appear for each construct, how loop bounds are captured and normalized, where SIMD access groups are attached, and how host/device or 32/64-bit target differences alter pointer alignment and GEP index width.
