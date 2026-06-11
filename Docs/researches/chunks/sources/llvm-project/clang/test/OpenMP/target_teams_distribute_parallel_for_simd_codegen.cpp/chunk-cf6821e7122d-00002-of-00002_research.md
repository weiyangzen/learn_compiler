## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_codegen.cpp`

This chunk is a `FileCheck` expectation block for Clang OpenMP code generation. It verifies LLVM IR emitted for an outlined OpenMP `target teams distribute parallel for simd` region, specifically the worker-side loop scheduling, bounds handling, SIMD metadata, and atomic update behavior.

Important visible symbols and checks:

- `CHECK11` labels assert exact IR structure for one generated function/body.
- Local allocas include OpenMP loop state: `.omp.iv`, `.omp.lb`, `.omp.ub`, `.omp.stride`, `.omp.is_last`, plus user loop variable `i`.
- Runtime calls checked:
  - `@__kmpc_for_static_init_4(...)` initializes static scheduling for a 32-bit loop.
  - `@__kmpc_for_static_fini(...)` finalizes the distributed loop chunk.
- Loop bounds are initialized to `0..1023`, then overwritten from `.previous.lb.` / `.previous.ub.` arguments, and clamped so upper bound does not exceed `1023`.
- The loop body computes `i = 0 + omp.iv * 1`.
- The user-side operation is checked as:
  - `atomicrmw add ptr [[TMP0]], i32 1 monotonic, align 4`
- SIMD/vectorization-related metadata is checked through `!llvm.access.group` and `!llvm.loop`.

Dependencies and integration role:

- Depends on LLVM IR conventions, OpenMP runtime ABI names, and Clang’s OpenMP codegen shape.
- The test is tightly coupled to generated basic block names, alloca layout, scheduling calls, metadata placement, and instruction order.
- It validates integration between Clang OpenMP lowering and the `libomp` runtime entry points for static loop scheduling.

Risks:

- Highly brittle against harmless IR reshaping, alloca reordering, metadata numbering changes, or OpenMP codegen refactors.
- Runtime ABI call signatures are significant; changes to `__kmpc_for_static_init_4` usage would require test updates.
- The test asserts `monotonic` atomic ordering and `align 4`; changes in atomic lowering policy would break it.
- Because this is only a chunk, surrounding directives, target triples, function signatures, and full check-prefix context are not visible.

Study notes:

- This block is useful for understanding how Clang lowers a distributed OpenMP loop chunk into runtime-managed static scheduling.
- The `.omp.final.then` block stores `1024` into `i` only when `.omp.is_last` is true, reflecting final-iteration handling.
- Access-group and loop metadata checks indicate that SIMD lowering is expected to preserve vectorization metadata through loads, stores, and loop backedge.
