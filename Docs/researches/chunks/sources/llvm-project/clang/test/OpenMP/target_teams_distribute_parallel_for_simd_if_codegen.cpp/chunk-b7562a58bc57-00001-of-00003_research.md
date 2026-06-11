## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_if_codegen.cpp`

This is a Clang LLVM IR codegen regression test for `#pragma omp target teams distribute parallel for simd` with `if` clauses, including OpenMP 4.5 and OpenMP 5 behavior. It is driven by many `// RUN:` lines using `%clang_cc1`, `-emit-llvm`, `FileCheck`, PCH round-trips, host triples `x86_64`/`aarch64`, and an offload target `powerpc64le-ibm-linux-gnu`.

Important source symbols are declarations `fn1` through `fn6`, global `int Arg`, `gtid_test()`, template `tmain<T>(T Arg)`, and `main()`. The pragmas exercise unconditional target offload, `if(true)`, `if(false)`, `if(parallel: Arg)`, `if(parallel: false)`, and `if(Arg)`. Under `OMP5`, `gtid_test` also tests `if(simd: true) nontemporal(Arg)`.

The generated IR checks validate OpenMP offload lowering and runtime ABI calls. Visible expectations include `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_serialized_parallel`, `__kmpc_end_serialized_parallel`, and `__kmpc_for_static_init_4` / `__kmpc_for_static_fini`. The test also checks construction of `__tgt_kernel_arguments`, offload base/ptr/mapper arrays, map type and size globals, region IDs, offload fallback blocks, and outlined functions named from `__omp_offloading_...`.

The `CHECK1` path covers full OpenMP 4.5-style codegen. `if(false)` and `if(parallel:false)` are expected to lower to serialized parallel regions while still preserving target/teams/distribute structure. `if(Arg)` and templated `if(parallel: Arg)` capture boolean state into byte-sized temporaries and pass it through outlined functions and kernel arguments.

The `CHECK3` path covers `OMP5`. The visible distinction is `nontemporal(Arg)`, checked through `!nontemporal` metadata on the load/store involving `Arg`. Some OMP5 `if` lowering also produces duplicated outlined variants and split control flow for true/false paths, which makes these checks especially sensitive to codegen shape.

The `CHECK5` path begins the `-fopenmp-simd` mode expectations. In the visible portion, `gtid_test` lowers to local loop scaffolding instead of the full target runtime launch sequence, reflecting simd-only compilation behavior. The chunk ends before this check block completes.

Dependencies are Clang’s lit test infrastructure, `FileCheck`, `%clang_cc1`, OpenMP frontend/codegen support, PCH emission/loading, and the generated-check script noted in the header: `utils/update_cc_test_checks.py`. Runtime calls are ABI-level IR expectations, not linked execution in this test.

Risks and maintenance notes: these checks are highly brittle because they assert detailed IR structure, generated names, loop metadata, argument packing, and source-line-derived region labels such as `_l47`, `_l53`, `_l78`, `_l92`. The header uses replacement regexes to mask unstable offload names, but changes to OpenMP lowering, kernel argument layout, line numbers, or metadata placement can still require regenerating checks. Study this as an ABI/codegen contract test rather than as example application code.
