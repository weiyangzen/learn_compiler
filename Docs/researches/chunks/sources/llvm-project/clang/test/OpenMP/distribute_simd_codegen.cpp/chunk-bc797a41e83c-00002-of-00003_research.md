## `sources/llvm-project/clang/test/OpenMP/distribute_simd_codegen.cpp`

This chunk is FileCheck coverage for Clang OpenMP `distribute simd` code generation. The visible content is expected LLVM IR for several generated host/device variants, not normal executable test logic.

Purpose: verify emitted IR for OpenMP target offload, teams outlining, static scheduling, chunked scheduling, SIMD loop metadata, precondition handling, nontemporal/alignment metadata, and ABI differences across target triples/check prefixes.

Important symbols and patterns:
- User-facing C++ functions under test include `_Z23without_schedule_clausePfS_S_S_`, `_Z18static_not_chunkedPfS_S_S_`, `_Z14static_chunkedPfS_S_S_`, `_Z12test_precondv`, `_Z4fintv`, and template instantiation `_Z9ftemplateIiET_v`.
- Offload entry functions are named like `__omp_offloading_...__Z..._lNN` and usually call `__kmpc_fork_teams`.
- Outlined team bodies end in `.omp_outlined` and contain loop lowering details.
- Host offload setup uses `__tgt_target_kernel`, `.offload_sizes.N`, `.offload_maptypes.N`, base/ptr/mapper arrays, and `__tgt_kernel_arguments`.
- OpenMP runtime calls checked include `__kmpc_for_static_init_4`, `__kmpc_for_static_init_4u`, `__kmpc_for_static_fini`, and `__kmpc_fork_teams`.
- SIMD/vectorization metadata is checked through `!llvm.access.group`, `!llvm.loop`, `!nontemporal`, `!nonnull`, `!align`, and `llvm.assume` alignment bundles.

Dependencies and integration role:
- This is part of Clang’s OpenMP codegen test suite and depends on LLVM IR textual stability under FileCheck.
- The checked IR integrates Clang OpenMP lowering with libomp/libomptarget ABI calls.
- Multiple `CHECK` prefixes represent different compilation modes or targets, visible through pointer width and ABI differences: some checks use 64-bit context slots/alignment, others 32-bit.
- `CHECK17`, `CHECK19`, and `CHECK21` show device-side outlined entry variants accepting a packed `__CONTEXT` pointer and unpacking captured variables before launching teams.

Behavior covered:
- `without_schedule_clause` lowers to a static loop over bounds `0..4571423`, index expression `33 + iv * 7`, with alignment assumption on `A`.
- `static_not_chunked` lowers a reverse-like index expression `32000000 - iv * 7`, final value `32`, and in some prefixes checks nontemporal metadata on `B` load and `A` store path.
- `static_chunked` uses unsigned loop comparisons, upper bound `16908288`, index expression `131071 + iv * 127`, and `__kmpc_for_static_init_4u` with chunk size `5`.
- `test_precond` checks preconditioned SIMD lowering for an `i8` loop bound based on `a < 10`, including captured-expression arithmetic, final linear update, and conditional/nontemporal SIMD paths in some prefixes.
- `ftemplate<int>` verifies template OpenMP lowering, including a captured `i16 aa`, runtime chunk value derived by sign-extending `aa`, loop bound `0..99`, and final value `100`.

Risks:
- These checks are brittle by design: small IR formatting, metadata numbering, ABI packing, or OpenMP lowering changes can invalidate many lines.
- The file tests exact runtime call variants and scheduling constants, so changes to OpenMP schedule lowering must update many prefixes consistently.
- Pointer-size-sensitive expectations differ across prefixes; accidental cross-target normalization could hide or introduce ABI regressions.
- Metadata expectations such as `!nontemporal`, `!llvm.access.group`, and `llvm.assume` are important because losing them may not alter functional behavior but can regress optimization semantics.

Study notes:
- Read each prefix as a separate expected IR configuration rather than one linear program.
- Track three layers: host wrapper/offload call, offload entry function, and `.omp_outlined` team loop body.
- For loop lowering, focus on bounds, signed vs unsigned comparisons, runtime schedule kind constants, chunk size, final linear value, and metadata on loop-carried loads/stores.
- For ABI-sensitive checks, compare context unpacking: 64-bit targets use `getelementptr inbounds i64`; 32-bit targets use `i32`.
