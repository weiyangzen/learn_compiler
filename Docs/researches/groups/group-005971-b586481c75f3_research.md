## `sources/llvm-project/clang/test/OpenMP/target_teams_generic_loop_codegen.cpp`
This is an OpenMP codegen regression test for `#pragma omp target teams loop` on a collapsed 2D loop with array reduction, `bind(parallel)`, `order(concurrent)`, `lastprivate(j)`, and `map(tofrom:sum)`. The source payload is intentionally small (`foo()` with `sum[10][10]`) while the bulk of the file is `FileCheck` coverage for host IR, AMDGPU device IR, and PCH round-trip stability.

Important symbols and configuration:
- `foo()` is the only user function; the pragma is the feature under test.
- `RUN:` lines exercise three paths: host/device split codegen for `amdgcn-amd-amdhsa`, normal host LLVM IR emission, and serialized PCH re-emission.
- The `HEADER` guard exists so the same source can be compiled directly and through PCH.
- Checks cover generated offload entrypoints such as `__omp_offloading_*__Z3foov_l22`, host outlined regions, device outlined regions, and multiple reduction helper functions.

Dependencies and integration role:
- Depends on Clang `-fopenmp` lowering, OpenMP offload codegen, `FileCheck`, and OpenMP runtime entrypoints such as `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_target_init`, `__kmpc_distribute_static_init_4`, `__kmpc_reduce_nowait`, and GPU reduction helpers.
- It validates that the front-end and runtime ABI agree on how a `target teams loop` with `collapse(2)` is split into teams-level distribution plus nested parallel worksharing, both on host IR and target IR.

Behavior the checks pin down:
- The collapsed `10 x 10` iteration space is linearized to `0..99`, then reconstructed with division/modulo in the inner outlined function.
- Host code launches a teams region with `__kmpc_fork_teams`, then a nested parallel region with `__kmpc_fork_call`.
- Device code enters through a kernel wrapper using `__kmpc_target_init/deinit`, then performs teams distribution and nested parallel execution.
- Reduction of `sum[10][10]` uses private temporary arrays (`SUM1`/`SUM4`) and explicit elementwise combine loops; the host path checks both critical-section and atomic fallback cases from `__kmpc_reduce_nowait`.
- `lastprivate(j)` is checked by storing `10` after the loop completes, matching the post-loop value of the inner induction variable.

Risks and brittleness:
- This test is heavily coupled to exact IR structure, helper naming patterns, scheduling/runtime call shapes, and even some literal scheduling codes, so runtime or lowering refactors can break it without semantic regressions.
- The array reduction checks are large and duplicated across host, GPU, and PCH modes, which makes maintenance expensive.
- GPU checks include low-level shuffle/inter-warp/global copy helpers; those are valuable ABI coverage but fragile against backend/runtime implementation changes.

Study notes:
- Read this as a lowering map from a single pragma to multiple outlined functions rather than as ordinary C++.
- Compare the host `.omp_outlined`/`.omp_outlined.omp_outlined` pair with the GPU kernel wrapper plus two outlined bodies; that is the clearest view of how `teams` and `parallel` are separated.
- The presence of `!llvm.access.group`/`!llvm.loop` metadata around inner loops is part of the `order(concurrent)`/loop-lowering story worth following when studying OpenMP loop semantics.

## `sources/llvm-project/clang/test/OpenMP/target_teams_generic_loop_codegen_as_distribute.cpp`
This test checks a different lowering choice for `#pragma omp target teams loop`: because the loop body contains a call to `foo(j)`, Clang should lower the outer loop as a teams `distribute`-style region instead of introducing nested parallel loop codegen. The comment states the intent directly: without an assume-no-nested-parallelism hint, presence of a call means it “must use `distribute`”.

Important symbols and configuration:
- `extern int foo(int i);` is the key dependency that forces the alternative lowering path.
- Global `int N = 100000;` drives VLA-sized local arrays `a[N]` and `b[N]` in `main()`.
- `RUN:` lines mirror the previous test: host/device offload IR, plain host IR, and PCH round-trip.
- The tested outlined entrypoints are `__omp_offloading_*_main_l27` and one outlined worker body; unlike the previous file, there is no nested parallel outlined function or reduction helper set.

Dependencies and integration role:
- Depends on Clang offload lowering, `FileCheck`, VLA lowering support (`llvm.stacksave/stackrestore` on host), and OpenMP runtime entrypoints such as `__kmpc_fork_teams`, `__kmpc_target_init/deinit`, and `__kmpc_distribute_static_init_4` or `__kmpc_for_static_init_4`.
- It serves as a regression test for the compiler’s decision logic: when the body is not safely parallelized as nested worksharing, the loop is assigned directly across teams/worksharing iterations and the inner `j` loop remains sequential.

Behavior the checks pin down:
- Host `main()` materializes VLA storage for `a` and `b`, saves/restores the stack, and forwards VLA extents plus base pointers into the offload entry.
- The offload entry passes five captured values into `__kmpc_fork_teams`: `N`, VLA extent for `a`, `a`, VLA extent for `b`, and `b`.
- The outlined region computes the iteration upper bound from `N`, guards empty ranges, and performs static distribution over the outer `i` loop only.
- Inside each assigned `i`, the inner `for (j = 0; j < N; ++j)` stays as a normal sequential loop containing the call `_Z3fooi`.
- GPU IR uses `__kmpc_distribute_static_init_4`/`fini`; host IR uses `__kmpc_for_static_init_4`/`fini`, but both preserve the same single-level structure.

Risks and brittleness:
- The test encodes exact VLA capture order and exact outlined-function signatures; changes in capture packing or ABI details will require wide check updates.
- It relies on specific loop-shape algebra for computing `0 .. N-1`, including explicit `sub/sdiv/sub` steps, which are implementation details rather than user-visible semantics.
- Because the motivating rule is described in a comment, this file is important for preserving intended lowering policy, but the policy itself may evolve as OpenMP runtime assumptions change.

Study notes:
- This is a useful contrast case against `target_teams_generic_loop_codegen.cpp`: there, the compiler forms teams plus nested parallel worksharing; here, the compiler keeps only outer-loop distribution and leaves the inner loop serial.
- Focus on the absence of reduction helpers and nested outlined parallel bodies; that absence is the main signal this test is protecting.
- The host and GPU forms are structurally similar enough to study side by side if you want to understand which parts are frontend policy and which parts are target-runtime plumbing.
