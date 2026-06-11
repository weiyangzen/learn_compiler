## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_private_messages.cpp`
- Purpose: negative semantic/parser test for `#pragma omp target teams distribute parallel for private(...)`, validated with `-verify` under both `-fopenmp` and `-fopenmp-simd`.
- Important symbols/config: synthetic types and globals are chosen to trigger specific `private` failures: incomplete `S1`, `const` objects `b/c/d/f/ca/da`, static shared `S2::S2s`, classes `S4`/`S5` with inaccessible default constructors, threadprivate `h`, and reference `j` paired with `allocate(omp_thread_mem_alloc: j)`.
- Dependencies: relies on Clang verify comments and OpenMP allocator identifiers; no runtime execution. Diagnostics depend on OpenMP clause parsing plus C++ access/type rules.
- Integration role: covers clause parsing recovery, duplicate data-sharing conflicts (`firstprivate(i), private(i)`), shared-vs-private classification, allocator validation, and nesting behavior inside surrounding `distribute` regions.
- Risks: brittle expected text around constructor-access wording, `const` handling, and allocator diagnostics; small semantic changes in OpenMP data-sharing rules could invalidate many adjacent expectations.
- Study notes: the useful patterns are “bad syntax”, “bad list item category”, and “bad interaction with another clause”. `ba` is a notable allowed case because `S2` has a mutable field, while `ca`/`da` remain rejected.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_proc_bind_codegen.cpp`
- Purpose: codegen regression test for `proc_bind(master|spread|close)` on `target teams distribute parallel for`, using LLVM IR `FileCheck` on a PowerPC offload target.
- Important symbols/config: `main()` exercises `spread` and `close`; template `tmain<T>()` exercises `master`. The generated IR is checked for `__tgt_target_kernel`, outlined offload entrypoints, `__kmpc_fork_teams`, nested `__kmpc_fork_call`, and especially `__kmpc_push_proc_bind` with distinct enum values `4`, `3`, and `2`.
- Dependencies: `%clang_cc1`, `-fopenmp-targets=powerpc64le-ibm-linux-gnu`, PCH replay, and `FileCheck`. The `-fopenmp-simd` runs assert absence of `__kmpc`/`__tgt` calls.
- Integration role: ties front-end clause parsing to concrete runtime lowering. It also checks host fallback calls to outlined functions when `__tgt_target_kernel` returns nonzero.
- Risks: highly sensitive to IR shape, helper signatures, struct layout of `__tgt_kernel_arguments`, and numeric proc_bind encoding. Auto-generated checks reduce manual drift but still lock in lowering details.
- Study notes: the core lowering pattern is host stub -> offload entry -> teams outlined fn -> parallel outlined fn; `proc_bind` is injected at the teams-to-parallel handoff via `__kmpc_push_proc_bind`.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_proc_bind_messages.cpp`
- Purpose: diagnostic test for `proc_bind` clause parsing and version-gated accepted keywords on this directive.
- Important symbols/config: template `tmain` and non-template `main` duplicate the same cases to verify behavior in both generic and concrete contexts. `omp50` accepts `master|close|spread`; `omp51` wording additionally allows `primary`.
- Dependencies: `%clang_cc1 -verify`, with both `-fopenmp` and `-fopenmp-simd`, plus explicit `-fopenmp-version=50` runs to split expected diagnostics by version.
- Integration role: guards parser recovery (`missing '('`, missing `')'`, empty clause), duplicate-clause rejection, invalid identifier rejection, and acceptance of legal forms including interaction with an enclosing `parallel proc_bind(close)`.
- Risks: mostly diagnostic-string brittleness, especially across spec version wording (`master` vs `primary`) and duplicate-clause phrasing.
- Study notes: this file is narrow by design; unlike the codegen test, it verifies syntax/semantic acceptance only, not runtime lowering.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_reduction_codegen.cpp`
- Purpose: large codegen regression for `reduction(+: ...)` on `target teams distribute parallel for`, covering host/offload lowering, nested outlined regions, reduction helpers, lambda capture cases, and 64-bit vs 32-bit targets.
- Important symbols/config: `main()` reduces static `sivar`; template `tmain<T>()` reduces `t_var`; `LAMBDA` mode embeds nested lambdas inside the target-parallel loop. Checks cover `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_for_static_init_*`, per-thread local reduction temps, reduction lists, `__kmpc_reduce_nowait`, `atomicrmw add`, and generated `.omp.reduction.reduction_func` helpers.
- Dependencies: dual architecture runs (`powerpc64le`, `i386`), PCH replay, `FileCheck`, and `-fopenmp-simd` negative checks. Pointer-size differences are explicitly checked through 8-byte vs 4-byte pointer IR.
- Integration role: validates the end-to-end lowering shape for target+teams+parallel+for+reduction, including local accumulation in inner outlined functions and final combine in outer outlined functions. The lambda variant verifies capture plumbing through outlined/device code.
- Risks: very brittle to IR naming, helper signatures, reduction-list layout, and target ABI details. The lambda path adds extra instability because closure layout and capture emission can change independently of OpenMP logic.
- Study notes: read it in layers: host launch stub, outer teams region, inner parallel loop, then reduction combiner helpers. The 32-bit checks are mainly ABI sanity; the reduction algorithm is structurally the same.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_reduction_messages.cpp`
- Purpose: exhaustive negative semantic test for `reduction(...)` on this directive across OpenMP 4.5, 5.0, 5.2, and 6.0, under both `-fopenmp` and `-fopenmp-simd`.
- Important symbols/config: rich test fixture intentionally spans incomplete type `S1`, operator accessibility in `S2`, overloaded arithmetic in `S3`, inaccessible constructors in `S4/S5`, assignment failure in `S6`, threadprivate variables `h` and `A::x`, references/array elements (`j/q/r/p`), plus allocator-related diagnostics. Version-specific expectations include deprecation of `-` in 5.2 and its rejection wording in 6.0.
- Dependencies: Clang verify comments, multiple `-fopenmp-version` modes, C++98/C++11 variants, and declared OpenMP allocator handles.
- Integration role: stress-tests parser recovery, reduction-identifier validation, list-item legality, const/shared/threadprivate restrictions, overloaded operator viability, “same object in all threads” checks, duplicate reduction entries, and spec-version evolution.
- Risks: this is one of the more brittle semantic suites because it couples OpenMP rules with C++ overload resolution, access control, reference aliasing, and changing spec text. A single diagnostic wording change can break many runs.
- Study notes: the template `tmain(T)` is important because it replays the same rules for both `int` and `float`, which is why some expectations mention arithmetic-type differences and operator validity per instantiated type.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_reduction_task_codegen.cpp`
- Purpose: codegen test for task reductions inside `target teams distribute parallel for reduction(task, +: ...)`, including scalar and array-section reductions plus nested `task in_reduction(...)`.
- Important symbols/config: `main(argc, argv)` reduces `argc` and the 2D section `argv[0:10][0:argc]`. IR checks cover firstprivate-style local reduction storage (`ARGC1`, stack `VLA` for flattened array bytes), `__kmpc_taskred_modifier_init` / `_fini`, `__kmpc_task_reduction_get_th_data`, task allocation via `__kmpc_omp_task_alloc`, task launch via `__kmpc_omp_task`, per-item init/combine helpers (`.red_init*`, `.red_comb*`), and final reduction functions for scalar+array data.
- Dependencies: `%clang_cc1`, exceptions enabled, PCH replay, and `FileCheck`; `-fopenmp-simd` runs again assert no OpenMP runtime lowering.
- Integration role: this is the bridge between OpenMP task-reduction semantics and device-style outlined execution. It verifies that both the outer teams-parallel loop and the nested task body receive task-reduction bookkeeping and that array-section reduction uses explicit byte-span initialization/combination.
- Risks: extremely sensitive to generated helper count, task-private struct layout, VLA/stacksave patterns, and atomic combine code for byte arrays. This is also ABI-heavy because array-section lowering is flattened into raw byte ranges.
- Study notes: the key concept is that task reduction is implemented twice: registration of reduction descriptors before spawning tasks, then normal reduction of the accumulated per-task data after loop completion. The array-section path is easier to follow if treated as “reduce a contiguous byte buffer”, not as a high-level 2D array.
