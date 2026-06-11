## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_iterating_callbacks.c`
Verifier regression suite for iterator-style helpers and the `may_goto`/loop machinery. Key symbols are `map`, `ringbuf`, `choice_arr`, callback state structs, and many small programs annotated with `__success`, `__failure`, `__msg`, `__retval`, or `__flag(BPF_F_TEST_STATE_FREQ)` to pin expected verifier outcomes across `bpf_loop()`, `bpf_for_each_map_elem()`, `bpf_user_ringbuf_drain()`, `bpf_find_vma()`, open-coded iterator helpers, and raw inline-assembly `may_goto` forms. Integration role is a high-density selftest for loop widening, iteration limits, nested callback state exploration, conditional loop breaking, and JIT/verifier handling of special jump opcodes; the main risk area is subtle state-pruning or precision bugs making invalid callback-carried state look safe.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_jeq_infer_not_null.c`
Tests nullability refinement from pointer-equality branches, especially that `JEQ/JNE` can turn `PTR_TO_SOCKET_OR_NULL` or `PTR_TO_MAP_VALUE_OR_NULL` into non-null pointers on the correct branch only. Important symbols are `map_xskmap` and the naked assembly programs using `bpf_sk_fullsock()` and `bpf_map_lookup_elem()` with explicit `r0/r7` comparisons plus log-message assertions. It integrates as a focused verifier dataflow test; study the branch polarity carefully because paired tests intentionally prove both the positive inference path and the forbidden branch that must remain nullable.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_jit_convergence.c`
Single x86_64 JIT convergence test that builds a complex branch/jump graph around random control flow, map lookup, and value updates. `map_hash`, `value_t`, the large inline-assembly CFG, and `__jited("pushq %rbp")` are the important anchors, showing this is about stable JIT codegen through merged conditional and unconditional jump paths rather than helper semantics alone. Risk is backend divergence: verifier acceptance may stay correct while JIT block layout or patching regresses.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_jit_inline.c`
Minimal JIT inlining smoke test for `bpf_get_current_task()` in an `fentry` program. The only important symbol is `inline_bpf_get_current_task()`, annotated with architecture-specific `__jited` patterns proving the helper becomes direct task-register access on x86_64 and arm64. Its integration role is ABI/codegen validation for a specific helper lowering; risk is architecture drift in emitted instructions.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_kfunc_prog_types.c`
Cross-program-type kfunc availability test covering task, cgroup, and cpumask kfunc families. Important symbols are the three helper wrappers `task_kfunc_load_test()`, `cgrp_kfunc_load_test()`, and `cpumask_kfunc_load_test()`, then their `raw_tp`, `syscall`, `tracepoint`, and `perf_event` entrypoints that all must load successfully. Integration role is matrix coverage for kfunc allowlists and refcounted acquire/release APIs; the main risk is program-type gating or reference-lifetime rules changing unevenly across kfunc families.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_ld_ind.c`
Covers `BPF_LD_IND`/`BPF_LD_ABS` verifier rules, especially calling convention clobbers, hidden helper-failure exits, and subprogram return-type restrictions. Key symbols are the handcrafted `BPF_LD_IND/BPF_LD_ABS` instruction encodings, `ldabs_subprog()/ldind_subprog()`, and the reject cases for `void` subprogs. Integration role is low-level instruction semantics testing at the verifier/BTF boundary; study notes are that these ops implicitly affect control flow and require `int`-typed subprogs, so they behave unlike ordinary inline assembly sequences.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_ldsx.c`
Architecture- and compiler-gated test suite for signed-load (`LDSX`) instructions on stack, context, and BPF arena memory. Important symbols are `arena`, the `#if` gate requiring supported targets and clang 18+, the stack sign-extension tests (`ldsx_s8/s16/s32`), invalid context-load cases, and arena-specific JIT/disassembly assertions using `bpf_arena_alloc_pages()` and `addr_space_cast`. Integration role is combined verifier and JIT coverage for new signed-load encodings; risks are target-specific codegen differences and address-space handling bugs in arena accesses.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_leak_ptr.c`
Exercises pointer-leak prevention into context memory and map values, including atomic updates that would hide pointer writes. `map_hash_8b` and the four naked programs are the important symbols; privileged paths may succeed while unprivileged ones assert `leaks addr` diagnostics, which is intentional. Integration role is security hardening coverage for pointer provenance rules; study notes are that plain stores and atomic stores are both checked, but rejection wording differs by destination type.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_linked_scalars.c`
Large regression file for linked-scalar IDs, constant-offset propagation, `sync_linked_regs()`, `regsafe()` pruning, and ALU32/ALU64 interaction. Important symbols are the many small naked tests around add/sub with positive or negative immediates, self-add, stale deltas, `BPF_ADD_CONST32` vs `BPF_ADD_CONST64`, iterator-triggered precision propagation, and stack writes used to turn bad deductions into concrete verifier failures. Integration role is verifier abstract-interpretation coverage; the main risk is unsound state pruning or wrong delta propagation silently converting unreachable `div by zero` checks into reachable ones.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_live_stack.c`
Very broad verifier liveness and stack-use/def regression suite spanning direct stack reads/writes, subprog argument tracking, callbacks, tail calls, iterator kfuncs, per-4-byte slot liveness, ancestor-frame propagation, and several known unsound-pruning reproducers. Key symbols are `map`, `array_map_8b`, `map_array`, many `__msg`-anchored logging tests, and a large set of helper/subprog callbacks used to force specific live-stack shapes across frames and checkpoints. Integration role is deep verifier implementation coverage for static liveness and cleanup; study it as a catalog of historical bugs where dead/live misclassification turns into type confusion, missed nullability, or loss of stack-derived pointer provenance.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_liveness_exp.c`
Synthetic complexity bomb for `analyze_subprog()` liveness analysis. The `C()` and `CALLS_50()` macros generate a 50-way branching call tree across `exp_sub1`..`exp_sub7`, with unique FP-derived offsets at each site so memoization by argument shape is defeated. Integration role is purely algorithmic guardrail testing; the expected failure message proves the verifier enforces a complexity limit instead of soft-locking or exploding memory.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_load_acquire.c`
Tests `BPF_LOAD_ACQ` atomic load instructions for valid sizes, pointer classes, alignment, and register validity, gated by `CAN_USE_LOAD_ACQ_STORE_REL`. Important symbols are the raw instruction encodings via `BPF_ATOMIC_OP`, the positive 8/16/32/64-bit stack tests, and the negative cases for scalar, ctx, packet, flow-key, sock, and invalid-register sources. Integration role is verifier front-end coverage for new atomic memory-ordering opcodes; risk is mismatch between verifier acceptance and JIT/backend support.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_loops1.c`
Basic loop/recursion regression set covering bounded loops, CFG shapes with back-edges, intentionally infinite loops, recursive-call rejection, and a specific SCC bookkeeping bug. Important symbols are the small naked programs plus helper subprogs like `bounded_recursion__1()` and the `maybe_exit_scc_bug1` reproducer. Integration role is foundational verifier loop detection coverage; study notes are that some failures report “loop detected” while others surface as “program is too large,” reflecting different verifier paths.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_lsm.c`
LSM program-type contract tests for return-value ranges, disabled hooks, and nullable hook arguments. Important symbols are the `lsm/...` section names, errno/bool/void return tests, disabled-hook cases, and the `BPF_PROG` C tests proving `file` is nullable in `lsm/mmap_file`. Integration role is program-type ABI validation; the main risk is kernel-side hook metadata changing and invalidating expected verifier constraints.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_lwt.c`
Validates direct packet access permissions and context-field access rules for LWT program types. Key symbols are the `lwt_in`, `lwt_out`, and `lwt_xmit` entrypoints, plus `bpf_skb_change_head()` and `tc_classid` access tests. Integration role is program-type-specific verifier policy coverage; study notes are that packet reads are broadly allowed, packet writes are only allowed for `lwt_xmit`, and `tc_classid` is rejected across these contexts.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_map_in_map.c`
Exercises map-in-map lookup semantics, nullability, state pruning, and inner-map pointer stability, with an extra ringbuf-in-map reference-tracking case in C. Important symbols are `map_in_map`, `rb_in_map`, the nested `bpf_map_lookup_elem()` sequences, and the C helpers `__rb_event_reserve()` / `__rb_event_submit()` that ensure an inner ringbuf pointer is treated as non-null once checked. Integration role is verifier coverage for inner-map pointer types and reference-based helpers; risk is confusion between outer map values, inner map pointers, and nullable lookups.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_map_ptr.c`
Tests direct `bpf_map *` pointer reads, invalid writes, member-offset validation, and unsupported ALU mixing with map pointers. Important symbols are `map_array_48b`, `map_hash_16b`, and the tests reading `struct bpf_map` fields or passing map pointers through arithmetic before helper calls. Integration role is privileged verifier coverage for exposed map metadata pointers; study notes are that some reads are CAP-gated and only a narrow read-only access pattern is supported.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_map_ptr_mixing.c`
Covers merging different map-pointer sources through calls and branches, including map pointers used for `bpf_map_lookup_elem()` and `bpf_tail_call()`. Important symbols are the array/hash/map-in-map maps, two `PROG_ARRAY` definitions with fixed auxiliary programs, and the top-level tests that intentionally merge either compatible or incompatible map identities. Integration role is pointer-type unification/pruning coverage; main risk is the verifier over-generalizing distinct map pointers and permitting wrong helper usage or unsafe tail-call targets.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_map_ret_val.c`
Small suite around helper-return handling for `bpf_map_lookup_elem()` and bad pseudo-map-FD loads. Important symbols are `map_hash_8b`, the raw `BPF_PSEUDO_MAP_FD` encoding for an invalid FD, and the reject cases for dereferencing nullable results or misaligned map-value writes. Integration role is classic verifier contract testing: helper inputs must be valid map FDs and nullable helper returns must be checked before access.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_masking.c`
Pure arithmetic tests for the verifier’s value-masking reasoning, using a standard subtract/or/neg/sign-shift idiom to clamp out-of-range values to zero. There are no maps or helpers beyond test annotations; the important structure is the many near-duplicate programs that vary operand signedness and widths to prove both out-of-bounds-to-zero and in-bounds preservation cases. Integration role is scalar range-analysis coverage, especially around 32-bit/64-bit interaction.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_may_goto_1.c`
Low-level tests for raw `may_goto` instruction translation and batching, using explicit `BPF_JCOND` encodings and `__xlated` expectations on x86_64/s390x/arm64. Important symbols are the three entrypoints with different offset batches and the expected expanded instruction streams. Integration role is translator/JIT frontend validation for a special jump opcode; risk is instruction expansion or hidden-state management changing across backends.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_may_goto_2.c`
C-language counterpart to the raw `may_goto` tests, relying on `bpf_experimental.h` loop macros such as `can_loop`. Important symbols are global `gvar` and three loops over `tmp[3]`, which collectively exercise compiler-generated `may_goto` lowering in ordinary C control flow. Integration role is end-to-end coverage from C source through LLVM/BPF lowering into verifier-accepted code.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_meta_access.c`
XDP metadata window access tests around `xdp_md->data_meta`, `data`, and `data_end`. Important symbols are the twelve small naked programs that vary pointer arithmetic order, bounds checks, helper invalidation (`bpf_xdp_adjust_meta`), and atomic-derived offsets to prove when meta-region reads are valid. Integration role is verifier packet/meta-pointer relation coverage; risk is unsound bounds reasoning when metadata and packet data ranges are mixed.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_movsx.c`
Architecture- and clang-gated tests for `MOVSX` sign-extension instructions in both 32-bit and 64-bit forms, with range-check and var-off scenarios. Important symbols are the `mov32sx_*` and `mov64sx_*` programs, plus negative tests like sign-extending `r10` and the unsigned-range cases that depend on precise signedness propagation. Integration role is verifier and backend support coverage for v4 sign-extension instructions; study notes are that some unprivileged expected xlated output depends on speculation hardening.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_mtu.c`
Single tc ingress test around `bpf_check_mtu()` and stack initialization. The key symbol is `tc_uninit_mtu()`, which intentionally passes an uninitialized `mtu` stack slot to a helper and expects only the unprivileged path to reject with an invalid stack read. Integration role is helper argument-initialization coverage for MTU checking in tc context.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_mul.c`
Focused verifier arithmetic precision test for multiplication on uncertain values. The single `fentry` program `mul_precise` constructs a tnum-like value from `bpf_get_prandom_u32()`, multiplies by 3, masks with 4, and expects the masked bit to stay provably zero. Integration role is abstract-multiplication precision coverage; a regression would over-approximate the product and make the unreachable branch appear possible.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_netfilter_ctx.c`
Netfilter context-access suite validating field sizes, read-only rules, and a realistic packet parse using `bpf_dynptr_from_skb()`/`bpf_dynptr_slice()`. Important symbols are `struct bpf_nf_ctx`, invalid raw field access tests, and `with_valid_ctx_access_test6()` which reads both `skb` and `state` and branches on IP/TCP fields. Integration role is verifier ABI coverage for the netfilter program context; risk is context-layout or read/write policy drift.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_netfilter_retcode.c`
Minimal netfilter return-code validation. The four programs show that exit values must be known and constrained to `[0,1]`, with tests for unknown, valid `0/1`, and invalid `2`. Integration role is program-type return ABI enforcement.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_or_jmp32_k.c`
Single regression test around 32-bit OR/branch interactions on partially known scalars. The inline assembly performs ALU32 masking and several jump refinements, then tries to turn a wrong deduction into an invalid memory write. Integration role is branch/range precision coverage for `jmp32`; risk is incorrect narrowing of 32-bit subregister state.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_precision.c`
Precision-backtracking regression suite covering negation, endian conversions, load-acquire/store-release, loop checkpoints, conditional ops with `r10`, LSM return-range tracking, and many atomic fetch/cmpxchg precision paths. Important symbols are `precision_map`, extensive `__msg` expectations for `mark_precise`, and raw atomic/load-acquire instruction encodings that force stack or map values into precise-offset arithmetic. Integration role is deep verifier backtracking coverage; study notes are that the log assertions are as important as load success because they pin exactly where precision must propagate.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_prevent_map_lookup.c`
Two negative tests ensuring `bpf_map_lookup_elem()` rejects unsupported map types. Important symbols are `map_stacktrace` and `map_prog2_socket`, with expected failures for stack-trace and prog-array maps being passed as lookup targets. Integration role is helper-API policy coverage, preventing accidental generic lookup support on special map types.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_private_stack.c`
Architecture-gated JIT and verifier tests for private per-program stacks, nested stack-depth accounting, callbacks, exceptions via `bpf_throw()`, async timer callbacks, and max-depth calculation. Important symbols are the `array` map with `bpf_timer`, `subprog1/subprog2`, timer callbacks, and many `__jited`/`__msg` expectations proving private-stack frame selection and cumulative depth math. Integration role is combined verifier/JIT/runtime ABI coverage for private stack support; the risk surface is large because exceptions, callbacks, and nested calls all stress the same stack accounting machinery.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_raw_stack.c`
Exercises raw stack initialization through `bpf_skb_load_bytes()`, including valid initialization, corruption of spilled registers, bounds errors, zero/negative lengths, and large accesses. Important symbols are the many tc/socket programs centered on `r6 = r10 + off` stack destinations and subsequent reads that distinguish initialized raw bytes from preserved spilled pointers. Integration role is verifier stack-state modeling coverage for helper-written stack memory; study notes are that helper writes can intentionally destroy spill metadata, which is the core of several reject cases.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_raw_tp_writable.c`
Single raw-tracepoint-writable negative test ensuring writes into the tracepoint buffer use fixed offsets only. `map_hash_8b` supplies a variable offset loaded from a map value, then `r6` (the writable TP buffer pointer) is advanced by that variable and written through, expecting `invalid variable buffer offset`. Integration role is buffer-access safety coverage for `raw_tracepoint.w`; risk is treating writable event buffers too much like ordinary memory.
