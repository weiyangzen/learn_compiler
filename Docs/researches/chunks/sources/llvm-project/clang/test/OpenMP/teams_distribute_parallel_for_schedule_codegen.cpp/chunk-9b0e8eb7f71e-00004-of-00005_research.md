## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_schedule_codegen.cpp`

This chunk is FileCheck coverage for Clang OpenMP target offload LLVM IR generation, focused on `teams distribute parallel for` scheduling paths. The visible checks cover generated host launch code, device outlined functions, nested outlined parallel regions, and template instantiations.

Purpose:
- Verifies lowering of OpenMP offloaded regions around source line suffixes `l148`, `l153`, `l158`, `l163`, `l168`, plus templated `_Z5tmainIiLi10EEiT_`.
- Checks both 64-bit-style IR under `CHECK17` and 32-bit-style IR under `CHECK19`, with different pointer alignments, argument widths, and VLA/offload argument handling.
- Ensures fallback host calls are emitted after failed `__tgt_target_kernel` launches.

Important symbols and configuration:
- OpenMP runtime calls: `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`, `__kmpc_dispatch_init_4`, `__kmpc_dispatch_next_4`, `__kmpc_dispatch_deinit`.
- Offload runtime call: `__tgt_target_kernel`.
- Kernel argument packing uses `struct __tgt_kernel_arguments`, `.offload_sizes.*`, `.offload_maptypes.*`, `.region_id`, base pointer arrays, pointer arrays, mapper arrays, and dynamic size arrays for VLA mappings.
- Scheduling constants are checked directly: visible values include `91`, `92`, `34`, `35`, and `33`, corresponding to distinct OpenMP scheduling/runtime modes as lowered into `__kmpc_*` calls.
- Loop metadata appears on dispatch-based inner loops via `!llvm.access.group` and `!llvm.loop`.

Dependencies and integration role:
- This is not application logic; it is a Clang regression test asserting exact LLVM IR shape.
- It integrates Clang OpenMP codegen with LLVM FileCheck and the OpenMP/offload runtime ABI.
- The test guards ABI-sensitive lowering: argument widths, pointer alignment, by-value captured schedule chunks such as `M`, VLA size propagation, and nested team/parallel outlined function signatures.

Risks:
- Highly brittle against harmless IR reshaping: temporary numbering, block names, metadata numbering, alloca layout, and source line suffixes can shift.
- Runtime schedule numeric constants are magic values in the checks; changes in enum values or lowering policy will require broad updates.
- The 32-bit and 64-bit check variants must stay semantically aligned despite different integer and pointer widths.
- Captured values are repeatedly cast through fixed-width allocas; ABI changes around opaque pointers, integer extension/truncation, or VLA sizing could break many checks.

Study notes:
- The lowering pattern is two-level: `__kmpc_fork_teams` creates a teams region, then `__kmpc_fork_call` creates nested parallel work over distributed bounds.
- Static schedules use `__kmpc_for_static_init_4`/`fini`; dynamic dispatch-like schedules use `__kmpc_dispatch_init_4`, repeated `__kmpc_dispatch_next_4`, then `__kmpc_dispatch_deinit`.
- Outer combined-loop bounds are carried into inner outlined functions as `DOTPREVIOUS_LB/UB`.
- The body being checked is simple (`A[i] = 0`), so most of the value is in verifying OpenMP scheduling, offload argument packing, and ABI details rather than computation.
