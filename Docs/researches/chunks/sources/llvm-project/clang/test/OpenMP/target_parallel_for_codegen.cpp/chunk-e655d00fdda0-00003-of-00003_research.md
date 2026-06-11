## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_codegen.cpp`

This chunk is FileCheck expectation text for Clang OpenMP target/parallel-for LLVM IR codegen. The visible section validates emitted host fallback paths, device outlined functions, OpenMP runtime calls, target kernel argument packing, task lowering, VLA mapping, class/member/template/static function offload cases, and loop scheduling variants.

Important symbols and patterns:
- `__tgt_target_kernel` calls validate libomptarget ABI setup using `__tgt_kernel_arguments`: version-like `4`, argument count, base pointer arrays, pointer arrays, sizes, maptypes, mapper pointers, tripcount/flags fields, and launch dimensions.
- `@.offload_sizes.*`, `@.offload_maptypes.*`, and `*.region_id` globals are expected offload metadata inputs.
- `__kmpc_fork_call` launches outlined parallel regions for generated target entry functions.
- `__kmpc_for_static_init_4`, `_8`, `_8u`, `__kmpc_for_static_fini`, `__kmpc_dispatch_init_4`, `__kmpc_dispatch_next_4`, and `__kmpc_dispatch_deinit` check static and dynamic loop scheduling lowering.
- Cancellation paths are checked through `__kmpc_cancel` and `__kmpc_cancellationpoint`.
- Task lowering is covered by `.omp_task_privates_map.`, `.omp_task_entry.`, `__kmpc_omp_task`, private storage structs, and noalias metadata declarations.
- Generated offload functions include visible mangled regions for `_Z3fooi` at lines `103`, `110`, `128`, `136`, `160`; member function `_ZN2S12r1Ei_l232`; static function `_ZL7fstatici_l214`; and template instantiation `_Z9ftemplateIiET_i_l197`.

Dependencies are mostly ABI-facing: LLVM intrinsics such as `llvm.memcpy`, `llvm.stacksave`, `llvm.stackrestore`, and `llvm.experimental.noalias.scope.decl`; OpenMP runtime entry points from `libomp`; and target-offload runtime entry points from `libomptarget`. The test also depends heavily on FileCheck variable captures like `[[TMP...]]`, regexes for generated offload names, and metadata captures such as `[[META19]]` and `[[ACC_GRP21]]`.

Integration role: this is a regression test for Clang’s OpenMP code generator. It locks down how captured scalars, short/char casts, arrays, VLAs, structs, member `this`, templates, static functions, `if` clauses, fallback execution, and loop bounds are represented in LLVM IR for target parallel regions.

Risks and fragility:
- The checks are very sensitive to IR instruction order, temporary numbering shape, ABI struct field order, and alignment details.
- Runtime ABI changes to `__tgt_kernel_arguments` or OpenMP scheduling calls would require coordinated updates.
- Several checks intentionally assert narrow integer handling by storing/loading `i16` or `i8` through `i32` casted allocas; this is useful but brittle around frontend cleanup changes.
- VLA size calculations and stack restore checks are important because incorrect sizes or lifetime handling would affect offload mapping correctness.

Study notes: read this chunk as expected IR, not executable source. The most useful landmarks are the `CHECK19-LABEL` blocks: each one corresponds to one emitted function or outlined parallel region. Within each block, follow the pattern `capture/load -> kernel args or fork_call -> loop runtime init -> loop body -> fini/fallback`.
