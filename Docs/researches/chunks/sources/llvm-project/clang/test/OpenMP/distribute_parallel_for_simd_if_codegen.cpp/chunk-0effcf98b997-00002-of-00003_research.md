## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_if_codegen.cpp`

This chunk is a `FileCheck`-driven Clang codegen test, not runtime logic. The visible portion verifies LLVM IR emitted for several `OpenMP distribute parallel for simd if(...)` shapes across ordinary host lowering and target offload lowering, including templated entry points (`_Z5tmainIiEiT_`), helper functions (`_Z9gtid_testv`), and nested outlined regions.

**Purpose**
- Checks that Clang lowers combined OpenMP constructs into the expected outlined functions, loop scheduling calls, and fallback paths.
- Focuses on `if`-controlled behavior: when parallel/offload execution should use full OpenMP runtime dispatch versus serialized/plain loop execution.
- Also checks final-value handling (`store i32 100`) after the last iteration and propagation of loop bounds through nested outlined functions.

**Important symbols / configuration visible here**
- Check prefixes: `CHECK3`, `CHECK5`, `CHECK7`, `CHECK9`, `CHECK11`. These appear to represent different compile/config modes for the same source.
- Outlined functions:
  - `...omp_outlined`
  - `...omp_outlined.omp_outlined`
  - offload entry wrappers like `__omp_offloading_..._main_l81`, `..._l90`, `..._l99`, `...__Z5tmain..._l59`, `..._l65`, `..._l71`
- Runtime/offload APIs under test:
  - Host OpenMP: `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`, `__kmpc_fork_call`, `__kmpc_serialized_parallel`, `__kmpc_end_serialized_parallel`, `__kmpc_fork_teams`
  - Target offload: `__tgt_target_kernel`
- Captured control values:
  - `@Arg`
  - `DOTCAPTURE_EXPR_` / casted forms, used to preserve `if` condition into outlined/offloaded regions.
- IR metadata being asserted:
  - `!llvm.access.group`
  - `!llvm.loop`
  These checks matter because SIMD/vectorization-related lowering is expected to preserve loop/access metadata.
- Offload argument packaging:
  - `STRUCT___TGT_KERNEL_ARGUMENTS`
  - `.offload_sizes*`
  - `.offload_maptypes*`
  - base pointer / pointer / mapper arrays

**Dependencies**
- Depends on Clang OpenMP codegen conventions and the OpenMP runtime ABI (`__kmpc_*`).
- Offload cases depend on the target runtime ABI exposed via `__tgt_target_kernel`.
- Mangled helper calls `_Z3fn1v` through `_Z3fn6v` are used as observable loop bodies; this chunk only verifies their presence in emitted IR.

**Integration role**
- This file sits in Clang’s regression suite and guards codegen contracts, especially for:
  - nested combined construct outlining,
  - host vs serialized fallback lowering for `if(...)`,
  - teams/distribute lowering on target regions,
  - passing scalar captured values into offloaded outlined functions,
  - consistency of static scheduling and loop-bound clamping (`ub` capped at `99`).
- The repeated host/offload patterns suggest this test is validating the same source construct under multiple frontend/codegen modes rather than multiple independent algorithms.

**Risks / fragility**
- Very brittle to harmless IR shape changes: variable naming patterns, outlining depth, argument order, and metadata attachment are all asserted.
- Tight coupling to runtime ABI details means refactors in OpenMP lowering or target-kernel argument marshalling can cause widespread test churn.
- The offload checks assert both success-path calls to `__tgt_target_kernel` and host fallback calls when the runtime returns nonzero; changes in fallback strategy would break this.
- Captured-boolean handling is especially easy to regress: this chunk checks both direct branch-on-condition and passing the condition through casted outlined-function arguments.

**Study notes**
- Read this chunk as a catalog of lowering patterns:
  - plain sequential inner loop,
  - runtime-parallel inner loop via `__kmpc_fork_call`,
  - serialized parallel fallback via `__kmpc_serialized_parallel`,
  - target launch via `__tgt_target_kernel`,
  - nested teams -> parallel -> for outlining.
- `CHECK7`/`CHECK11` are the clearest places to study `if(...)` lowering because they show explicit condition capture and divergent IR paths.
- `CHECK9`/`CHECK11` are the offload-heavy sections; they show how Clang packages kernel arguments and emits host fallback stubs for failed launches.
- The repeated `store i32 100` after `.omp.final.then` is a useful marker for “last-iteration/finalization” behavior across different lowering modes.
