## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_codegen.cpp`

This chunk is FileCheck expectation data for Clang OpenMP code generation, focused on `teams distribute parallel for simd` lowering across multiple target/check prefixes. It validates emitted LLVM IR for host/device offload paths, outlined OpenMP regions, runtime calls, loop metadata, and ABI-sensitive argument packing.

Important visible symbols and patterns:
- `main` builds VLA-backed test data, prepares OpenMP target kernel arguments, invokes `__tgt_target_kernel`, and falls back to a host callable offload function on failure.
- `_Z5tmainIiLi10EEiT_` is a templated test function using a fixed `[10 x i32]` array, `TE = 0`, `TH = 128`, and target launch configuration.
- Offload entry functions such as `__omp_offloading_..._main_l166` and `__omp_offloading_...__Z5tmainIiLi10EEiT__l155` wrap device code and call `__kmpc_fork_teams`.
- Nested `.omp_outlined` functions model teams/distribute and parallel-for outlined regions.
- Runtime dependencies include `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`, `__kmpc_barrier`, `__kmpc_push_num_teams`, `llvm.stacksave`, `llvm.stackrestore`, `llvm.memcpy`, and `llvm.assume`.

The chunk compares multiple ABI/codegen variants:
- `CHECK25` appears to validate 64-bit pointer/alignment behavior, with `i64` casts for mapped scalar arguments and 8-byte pointer alignment.
- `CHECK27` validates a 32-bit style variant, with pointer allocas and offload arrays aligned to 4 bytes.
- `CHECK29` and `CHECK31` validate non-offload or host-only SIMD lowering where OpenMP runtime calls disappear and loops become direct IR with access-group loop metadata.

Integration role: this file is part of Clang’s OpenMP regression suite. It protects the exact IR contract for combined OpenMP constructs, including target argument layout via `struct __tgt_kernel_arguments`, map size/map type arrays, num-teams/thread-limit propagation, fallback call signatures, static scheduling, final linear-update behavior, and SIMD metadata emission.

Risks:
- The checks are intentionally brittle: small IR canonicalization, alignment, address-size, or OpenMP runtime ABI changes can require coordinated updates across many prefixes.
- ABI-sensitive stores into `[N x ptr]` arrays include scalar integer values in pointer-typed slots in the expected IR, so datalayout changes can affect check output.
- The nested outlined-region structure must remain consistent with runtime calling conventions; changing argument order or integer width would break device/host fallback compatibility.
- Loop metadata checks such as `!llvm.access.group` and `!llvm.loop` are important for SIMD semantics and can be accidentally lost during codegen refactors.

Study notes:
- Read the file as generated IR expectations, not application logic.
- Track each OpenMP level separately: target launch, teams region, distribute loop, parallel region, inner `for simd` loop.
- The key invariants are runtime call sequence, bounds clamping, final iteration update, fallback path, and architecture-specific pointer/alignment differences.
- `CHECK29`/`CHECK31` are useful contrast cases showing the same source-level loop lowered without target offload runtime scaffolding.
