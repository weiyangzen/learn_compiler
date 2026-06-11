## Partial: `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_schedule_codegen.cpp`

This chunk is a FileCheck-heavy Clang codegen test for OpenMP `target teams distribute parallel for simd` scheduling, including template/member-function cases and host fallback paths. It verifies generated LLVM IR rather than executable source behavior.

**Purpose:** Ensure Clang emits the expected OpenMP offload ABI calls, outlined functions, loop bounds, schedule runtime calls, mapper arrays, and fallback calls for several schedule forms across different check prefixes (`CHECK6`, `CHECK9`, `CHECK11`, `CHECK13`).

**Important symbols and generated entry points:**
- `_Z21teams_template_structv` constructs an `SS<int,123,456>` object and calls `SS<int,123,456>::foo`.
- `_ZN2SSIiLi123ELx456EE3fooEv` contains five target regions for visible source lines `l36`, `l41`, `l46`, `l52`, and `l58`.
- Offload entries follow the pattern `__omp_offloading_*__ZN2SS...fooEv_lNN` and call `__kmpc_fork_teams`.
- Nested outlined functions use `__kmpc_fork_call` for the `parallel for simd` part.
- `main` and `_Z5tmainIiLi10EEiT_` are checked under `CHECK13`, covering VLA mapping, template instantiation, runtime-sized loop bounds, and additional target regions around visible source lines `l154`, `l159`, `l164`, `l169`, `l174`, `l122`, `l127`, `l132`, and `l137`.

**OpenMP/runtime dependencies visible here:**
- Target offload ABI: `__tgt_target_kernel`, `__tgt_kernel_arguments`, `.offload_sizes*`, `.offload_maptypes*`, `.region_id`.
- OpenMP runtime calls: `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`, `__kmpc_dispatch_init_4`, `__kmpc_dispatch_next_4`, `__kmpc_dispatch_deinit`.
- LLVM intrinsics in `main`: `llvm.stacksave`, `llvm.stackrestore`, `llvm.memcpy`.

**Configuration/ABI details checked:**
- The test is sensitive to pointer size/alignment: `CHECK6`/`CHECK11` show 32-bit-style pointer alignment in places, while `CHECK9`/`CHECK13` show 64-bit pointer alignment.
- `CHECK6` verifies full offload setup for member template code: base pointer arrays, pointer arrays, mapper arrays, kernel argument struct fields, offload failure branches, and host fallback calls.
- `CHECK9` and `CHECK11` verify non-offload or host-side lowered loops directly inside `foo`, including repeated loop bodies over `[0, 122]`.
- `CHECK13` verifies richer host offload packaging for `main`, including VLA size propagation, scalar captures (`N`, `M`), array mapping, and fallback argument passing.

**Scheduling behavior visible:**
- Static scheduling appears through `__kmpc_for_static_init_4` with schedule constants such as `92`, `34`, `33`, and `91`.
- Dynamic/runtime dispatch paths appear through `__kmpc_dispatch_init_4` / `__kmpc_dispatch_next_4`, including large encoded schedule values like `1073741859`.
- Some regions pass chunk size `1`; others pass `61` or captured `M`.
- Loop bounds are repeatedly checked as `0..122` for the `SS` template case and runtime-derived `0..N-1` for VLA cases.

**Integration role:** This file protects Clang OpenMP code generation against regressions in target-region outlining, map-info construction, schedule lowering, template/member handling, VLA capture, and host fallback ABI shape. Small changes in Clang’s OpenMP lowering or runtime ABI will likely require coordinated updates to these checks.

**Risks and maintenance notes:**
- The checks are brittle by design: exact allocas, GEP order, alignment, temporary numbering patterns, and runtime constants are asserted.
- Schedule constants are opaque in the IR checks; maintainers need to know the OpenMP runtime encoding when updating them.
- The chunk is partial and ends mid-`CHECK13` block, so conclusions should stay limited to the visible generated checks.
- Because this is generated IR expectation text, readability is low; study it by grouping each target region into: host packaging, target entry, teams outline, parallel outline, loop body, and fallback path.
