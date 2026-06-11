## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_codegen.cpp`

This chunk is mostly `FileCheck` expectations for Clang LLVM IR generation around OpenMP `target teams distribute simd`. It validates both host-side offload launching and device-side outlined region lowering for functions such as `_Z3fooi`, `_Z3bari`, `S1::r1`, static `fstatic`, and template `ftemplate<int>`.

Important symbols and patterns:
- OpenMP runtime calls: `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_push_num_teams`, `__kmpc_for_static_init_4`, `__kmpc_for_static_init_4u`, and `__kmpc_for_static_fini`.
- Offload ABI structures: `__tgt_kernel_arguments`, `.offload_sizes.*`, `.offload_maptypes.*`, base pointer arrays, pointer arrays, mapper arrays, and generated region IDs.
- Generated outlined functions: `__omp_offloading_..._l97`, `_l111`, `_l118`, `_l142`, `_l180`, `_l197`, `_l215`, plus `.omp_outlined` team regions.
- ABI-sensitive checks differ by prefix: some use 64-bit pointer/context slots with `i64` and `align 8`, while others use 32-bit slots with `i32` and `align 4`.
- SIMD metadata is checked through `!llvm.access.group`, `!llvm.loop`, and in some variants `!nontemporal`.
- VLA and stack lifetime behavior is visible through `llvm.stacksave.p0`, dynamic `alloca`, stored VLA extent values, and `llvm.stackrestore.p0`.

Integration role: this test locks down Clang’s OpenMP codegen contract across host fallback, target-kernel launch, device wrapper unpacking, team distribution, static scheduling, SIMD loop metadata, scalar capture packing, VLA addressing, and pointer-width-specific ABI lowering.

Risks:
- The checks are intentionally brittle: small IR naming, alignment, ABI packing, metadata numbering, or OpenMP runtime-call signature changes can require broad updates.
- The offload wrapper sections are especially ABI-sensitive because they unpack generic context arrays as `i64` or `i32` slots and cast narrower values like `i16`/`i8`.
- The test depends on exact loop-shape lowering, including final-iteration stores like `store i32 10`, static schedule bounds clamping, and signed vs unsigned loop comparisons.

Study notes: read this as expected IR, not source behavior. The useful learning path is to trace one OpenMP construct from host launch setup, through generated `__omp_offloading_*` wrapper/context unpacking, into `.omp_outlined`, then through `__kmpc_for_static_init_*`, SIMD loop metadata, and final `__kmpc_for_static_fini`.
