## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_reduction_codegen.cpp`

This chunk is FileCheck expectation text for Clang OpenMP target offloading codegen, focused on `target teams distribute reduction` lowering. It validates generated LLVM IR for multiple reduction operators and contexts, including templated `tmain<int>` offload entries and `main` lambda-based cases.

Important visible symbols and patterns:
- Offload entry functions named like `__omp_offloading_...__Z5tmainIiET_v_l49`, `_l55`, `_l61`, `_l66`, `_l71`, `_l77`, `_l83`, and `main_l96`, `main_l112`, `main_l122`, `main_l133`, `main_l144`, `main_l155`, `main_l166`, `main_l177`, `main_l188`, `main_l199`.
- Each target region calls `__kmpc_fork_teams`, then an `.omp_outlined` function performs the loop and reduction.
- Loop distribution uses `__kmpc_for_static_init_4` and `__kmpc_for_static_fini`, with loop bounds normalized through `.omp.lb`, `.omp.ub`, `.omp.iv`, `.omp.stride`, and `.omp.is_last`.
- Team reductions use `__kmpc_reduce`, a `[1 x ptr]` reduction list, a generated `.omp.reduction.reduction_func`, and `.gomp_critical_user_.reduction.var`.
- Reduction mode `case1` performs locked/critical-style scalar combination followed by `__kmpc_end_reduce`.
- Reduction mode `case2` uses atomic lowering where available.

Reduction coverage visible here:
- Logical AND over `i8` booleans: identity `1`, short-circuit `land.*`, atomic fallback via `cmpxchg i8`.
- Logical OR over `i8` booleans: identity `0`, short-circuit `lor.*`, atomic fallback via `cmpxchg i8`.
- Bitwise AND on `i32`: identity `-1`, body `and`, atomic path `atomicrmw and`.
- Bitwise OR on `i32`: identity `0`, body `or`, atomic path `atomicrmw or`.
- Bitwise XOR on `i32`: identity `0`, body `xor`, atomic path `atomicrmw xor`.
- Signed max on `i32`: identity `-2147483648`, compare/select via `icmp sge` or `icmp sgt`, atomic path `atomicrmw max`.
- Signed min on `i32`: identity `2147483647`, compare/select via `icmp sle` or `icmp slt`, atomic path `atomicrmw min`.
- Multiplication reduction uses identity `1`; because there is no direct integer `atomicrmw mul`, the atomic path is a `load atomic` plus `cmpxchg` loop.

Dependencies are OpenMP runtime ABI calls and LLVM IR semantics: `__kmpc_fork_teams`, `__kmpc_for_static_init_4`, `__kmpc_reduce`, `__kmpc_end_reduce`, `atomicrmw`, `cmpxchg`, address-space-neutral `ptr`, and FileCheck regex captures such as `[[TMP0:%.*]]`, `[[GLOB1]]`, and `{{__omp_offloading_[0-9a-z]+_[0-9a-z]+}}`.

Integration role: this is a regression test locking down Clang’s IR generation for OpenMP target teams reductions. It verifies not just source-level semantics but exact ABI shape: outlined function signatures, captured reduction variables, reduction helper functions, static scheduling calls, atomic-vs-critical reduction paths, pointer alignment, and host/device differences such as `CHECK3` using 32-bit pointer-sized alignments while `CHECK9` shows 64-bit host-style alignments.

Risks and maintenance notes:
- The checks are intentionally brittle: harmless IR naming, alignment, attribute, or control-flow canonicalization changes can break them.
- Boolean reductions are especially sensitive because short-circuit lowering creates distinct `land.*` and `lor.*` blocks plus `cmpxchg` loops.
- The `main_l133` and similar cases show a visible cast pattern from `i64` storage/loading through `i32`; changes in capture ABI or integer promotion could affect these checks.
- Any OpenMP runtime ABI change to reduction list size, pointer alignment, or `__kmpc_reduce` arguments would require coordinated updates across many repeated check blocks.

Study notes:
- Read each offload region as three pieces: wrapper function, `.omp_outlined` loop body, and `.omp.reduction.reduction_func`.
- The reduction identity is a quick way to identify the operator.
- `case1` checks the non-atomic combine logic; `case2` checks the atomic fast path or CAS fallback.
- `CHECK3` and `CHECK9` appear to validate different compilation configurations/targets, so compare them for ABI-sensitive differences rather than treating repeated blocks as redundant.
