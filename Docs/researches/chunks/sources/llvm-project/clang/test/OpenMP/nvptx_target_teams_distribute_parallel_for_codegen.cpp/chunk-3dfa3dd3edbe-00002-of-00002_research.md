## `sources/llvm-project/clang/test/OpenMP/nvptx_target_teams_distribute_parallel_for_codegen.cpp`

Partial chunk of a Clang LLVM IR codegen test for OpenMP target offloading to NVPTX. The visible content is entirely `FileCheck` expectations, mainly under the `CHECK3` prefix, validating generated device-side IR for `target teams distribute parallel for` patterns inside a templated function instantiation `ftemplate<int>`.

Purpose:
- Verifies Clang emits the expected NVPTX OpenMP runtime calls and outlined functions for combined `teams distribute parallel for`.
- Checks kernel wrappers, outer distribute loops, nested parallel regions, and inner `for` worksharing loops.
- Covers fixed trip counts, collapsed/nested loop lowering, dynamic bounds from `N`, captured scalar values, arrays, and pointer-like captured variables.

Important symbols and runtime calls:
- Offload kernels:
  - `__omp_offloading_...__Z9ftemplateIiET_i_l44`
  - `__omp_offloading_...__Z9ftemplateIiET_i_l52`
  - `__omp_offloading_...__Z9ftemplateIiET_i_l59`
- Outlined regions:
  - `..._omp_outlined`
  - `..._omp_outlined_omp_outlined`
- Runtime entry/exit:
  - `__kmpc_target_init`
  - `__kmpc_target_deinit`
  - `__kmpc_global_thread_num`
- Teams/distribute scheduling:
  - `__kmpc_get_hardware_num_threads_in_block`
  - `__kmpc_distribute_static_init_4`
  - `__kmpc_distribute_static_init_8`
  - `__kmpc_distribute_static_fini`
- Parallel/worksharing:
  - `__kmpc_parallel_60`
  - `__kmpc_for_static_init_4`
  - `__kmpc_for_static_init_8`
  - `__kmpc_for_static_fini`

Configuration and ABI-relevant details:
- The generated IR assumes NVPTX-style 32-bit pointer alignment in allocas and loads, with many pointer allocas using `align 4`.
- Some loop counters are `i32`; collapsed or computed trip-count cases use `i64` scheduling APIs.
- The test distinguishes runtime calls by width:
  - `_4` variants for 32-bit loop bounds.
  - `_8` variants for 64-bit collapsed-loop iteration spaces.
- Captured scalar values are packed into `CAPTURED_VARS_ADDRS` arrays using `inttoptr` for scalar lower/upper bounds and values before passing to `__kmpc_parallel_60`.
- Array parameters are checked with attributes such as `nonnull`, `align 4`, and `dereferenceable(400)` or `dereferenceable(4000)`.

Visible test scenarios:
- Line 44 kernel validates a 10x10-style loop lowered to a combined distribute plus nested parallel-for, storing into `C[i][j]` with arithmetic involving `F` and constant `K = 10`.
- Line 52 kernel validates dynamic nested loop bounds using `N`, including precondition checks for positive extents, 64-bit collapsed iteration count computation, and reconstruction of `i`/`j` from a flattened induction variable.
- Line 59 kernel validates a dynamic one-dimensional loop over `N`, copying from pointer `V[i]` into fixed array `A[i]`.

Dependencies and integration role:
- Depends on Clang OpenMP device codegen producing stable LLVM IR structure for NVPTX.
- Depends on LLVM OpenMP device runtime ABI names and call signatures.
- Integrated as a regression test: changes in OpenMP lowering, runtime ABI, loop collapsing, capture packing, or pointer alignment will cause `FileCheck` mismatches.

Risks:
- Highly brittle to harmless IR reshaping, temporary naming, scheduling code motion, or attribute changes.
- Captured scalar-as-pointer checks via `inttoptr` are ABI-sensitive and could change if capture lowering changes.
- The test locks in exact control-flow structure for loop preconditions, clamping of upper bounds, and finalization calls.
- Signed vs unsigned comparisons are important here: visible checks include `icmp ule`, `icmp slt`, `icmp sle`, and `icmp sgt`; changing loop canonicalization could break expected semantics.

Study notes:
- Read the pattern as three layers: kernel wrapper, teams distribute outlined region, nested parallel-for outlined region.
- The outer distribute region chunks work across teams using `__kmpc_distribute_static_init_*`; the inner outlined region divides each team chunk among threads using `__kmpc_for_static_init_*`.
- For collapsed loops, Clang computes a flattened iteration space, schedules it, then reconstructs source loop indices with division, multiplication, subtraction, and truncation.
- The `worker.exit` branch after `__kmpc_target_init` is part of OpenMP target runtime control flow: only `-1` executes user code in the visible checks.
