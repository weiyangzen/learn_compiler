## `sources/llvm-project/clang/test/OpenMP/target_teams_codegen.cpp`

**Purpose:** This chunk is FileCheck-based expected LLVM IR for Clang OpenMP `target teams` code generation. It validates host/offload wrapper emission, outlined team/parallel regions, captured variable ABI lowering, VLA handling, mapper arrays, fallback paths, and target-specific integer/pointer-width differences.

**Important symbols/configuration:** It checks generated functions named like `__omp_offloading_*__Z3fooi_l172`, `__Z6bazzzziPi_l200`, `__ZL7fstatici_l227`, `__ZN2S12r1Ei_l245`, and `__Z9ftemplateIiET_i_l210`. Runtime entry points include `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_push_num_teams`, `__kmpc_global_thread_num`, plus `llvm.stacksave/stackrestore` for VLAs. Metadata checks cover `!nonnull` and `!align`.

**Dependencies:** The test depends on LLVM FileCheck syntax and Clang OpenMP codegen conventions. Runtime ABI assumptions are visible through `__tgt_kernel_arguments`, `.offload_sizes.*`, `.offload_maptypes.*`, region-id globals, and OpenMP runtime calls.

**Integration role:** This is a regression test for OpenMP offloading ABI stability. `CHECK3`, `CHECK9`, and `CHECK11` appear to cover different target/data-layout variants, especially 32-bit versus 64-bit context packing and alignment. The host-side paths build base/ptr/mapper/size arrays, call `__tgt_target_kernel`, and emit local fallback calls on offload failure or `if`-clause false paths.

**Risks:** The checks are intentionally brittle: small IR naming, alignment, capture layout, map entry count, or runtime ABI changes will break them. Scalar captures are sometimes widened into pointer-sized slots, then reloaded as narrower types; this is ABI-sensitive and easy to regress. VLA size computations and struct/array alignments are especially target-dependent.

**Study notes:** Focus on how target regions become offload entry wrappers, then teams outlined functions, and sometimes nested parallel outlined functions via `__kmpc_fork_call`. Compare `CHECK9` versus `CHECK11` to understand context array slot width differences (`i64` vs `i32`). The visible examples cover scalar firstprivate-like captures, arrays, struct members, VLAs, templates, static functions, member functions, `num_teams/thread_limit` pushing, and host fallback behavior.
