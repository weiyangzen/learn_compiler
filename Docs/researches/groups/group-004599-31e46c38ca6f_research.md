## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bpf_fastcall.c`
- Purpose: selftests for verifier/JIT `bpf_fastcall` recognition and spill/fill elision around `bpf_get_smp_processor_id()`, plus related kfunc rewrite cases.
- Important symbols/config: many `SEC("raw_tp")` naked asm programs; `__arch_*`, `__xlated`, `__log_level`, and `__msg` annotations encode expected translated instruction streams and stack depth. `simple`, `canary_*`, `wrong_*`, `partial_pattern`, `min_stack_offset`, `bad_*`, `invalidate_one_subprog*`, `subprogs_use_independent_offsets`, `may_goto_interaction_*`, `bpf_loop_interaction*`, `cumulative_stack_depth*`, and kfunc tests each isolate a verifier rewrite edge case.
- Dependencies/integration: depends on libbpf test annotations from `bpf_misc.h`, helper IDs from `bpf_helpers.h`, raw instruction construction from `filter.h`, and kfunc declarations from `bpf_kfuncs.h`; it feeds the verifier selftest harness by asserting accept/reject and exact xlated forms.
- Risks/study notes: architecture-specific behavior matters heavily here: x86 verifier rewrites helper calls, while arm64/riscv64 leave them to JIT, so instruction indexes are part of the contract. Main study theme is when stack slots cease to be “private” enough for fastcall rewrite: aliasing through fixed/varying offsets, helper/subprog writes, different sizes/bases/regs, `may_goto`, `bpf_loop`, cumulative stack accounting, and kfunc call-site rewriting.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bpf_get_stack.c`
- Purpose: validates range refinement on return value `R0` from `bpf_get_stack()` and `bpf_get_task_stack()`.
- Important symbols/config: `struct test_val`; `map_array_48b` and `map_hash_48b`; `stack_return_r0_within_range()` checks helper return bounds against buffer extents, while `return_r0_range_is_refined()` ensures positive `bpf_get_task_stack()` result becomes valid length for `bpf_seq_write()`.
- Dependencies/integration: uses `bpf_map_lookup_elem`, `bpf_get_stack`, `bpf_get_task_stack`, `bpf_seq_write`; `SEC("tracepoint")` and `SEC("iter/task")` cover two verifier contexts.
- Risks/study notes: this file is about post-helper scalar range tracking, not stack walking correctness. Watch how sign-extension of `r0`, NULL checks, and buffer provenance from map lookups are used to force verifier precision.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bpf_trap.c`
- Purpose: tests verifier handling of `__bpf_trap()` in reachable vs dead code.
- Important symbols/config: `bpf_trap_with_simple_c`, `bpf_trap_at_func_end`, `dead_bpf_trap_in_middle`, `live_bpf_trap_in_middle`; the disabled `__builtin_trap` case is gated by `#if __clang_major__ >= 21 && 0`.
- Dependencies/integration: uses tracing metadata macros from `bpf_misc.h`; `SEC("socket")` provides a simple program type for control-flow validation.
- Risks/study notes: reachable trap sites are expected to fail with the verifier’s “unexpected __bpf_trap()...” diagnostic, while dead-code traps must not poison validation. Good file for studying interaction between CFG pruning and trap semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bswap.c`
- Purpose: covers byte-swap ALU ops (`bswap16/32/64`, `be*`, `le*`) and verifier range propagation through them.
- Important symbols/config: architecture/clang gate at top; direct value tests `bswap_16/32/64`; macro `BSWAP_RANGE_TEST` generates log-based range proofs; `bswap_reset_reg_id()` checks that endian conversion resets the register ID enough to avoid reusing pointer-like reasoning.
- Dependencies/integration: uses `bpf_get_prandom_u32` and `bpf_ktime_get_ns`; tests rely on verifier log strings and on arch/JIT support for CPUv4 instructions.
- Risks/study notes: dual purpose file: runtime semantics of swap ops and abstract-interpretation precision. The fallback `dummy_test()` shows these tests are toolchain/JIT capability sensitive.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_btf_ctx_access.c`
- Purpose: validates BTF-typed context access rules for fentry programs.
- Important symbols/config: `btf_ctx_access_accept`, `ctx_access_u32_pointer_accept`, three narrow-load rejectors, and `ctx_access_const_void_pointer_accept`; rejection messages assert that pointer arguments in BTF ctx must be loaded as 8-byte slots.
- Dependencies/integration: depends on BTF-enabled attach points like `fentry/bpf_modify_return_test` and `fentry/bpf_fentry_test9/10`.
- Risks/study notes: narrow loads from BTF ctx argument slots are the core negative case. This file is a small, focused reference for “ctx slot contains pointer value, not pointee.”

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_btf_unreliable_prog.c`
- Purpose: defines a kprobe program with intentionally wrong context typing to mark it unsuitable for freplace/BTF-based trust.
- Important symbols/config: `struct whatever {}` and `btf_unreliable_kprobe(struct whatever *ctx)`; comment explicitly says context type is wrong.
- Dependencies/integration: includes `vmlinux.h`, tracing helpers, and CO-RE headers, but the program body is trivial.
- Risks/study notes: the significance is metadata, not instructions. Useful as a negative fixture when studying how selftests distinguish “loadable” from “BTF-reliable/replacable.”

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_cfg.c`
- Purpose: exercises verifier CFG validation: unreachable instructions, out-of-range jumps, back-edges, and infinite loops.
- Important symbols/config: `unreachable*`, `out_of_range_jump*`, `loop*_back_edge`, `conditional_loop*`, `uncond_loop_after_cond_jmp`, and `never_ending_subprog()` / `uncond_loop_in_subprog_after_cond_jmp`.
- Dependencies/integration: plain `SEC("socket")` naked asm with expected `__msg`/`__msg_unpriv` diagnostics.
- Risks/study notes: distinguishes early `check_cfg()` style failures (“unreachable”, “jump out of range”, “back-edge”) from later infinite-loop detection after subprog expansion. Good compact map of verifier control-flow failure modes.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_cgroup_inv_retcode.c`
- Purpose: verifies return-code range enforcement for `cgroup/sock` programs.
- Important symbols/config: seven tiny programs vary `r0` from known-good `{0,1}` to wider scalar ranges, constant `2`, context pointer, and unknown scalar multiplication.
- Dependencies/integration: tied to cgroup socket hook semantics where only `[0,1]` is valid.
- Risks/study notes: file is mostly about exit-state scalar refinement. Negative cases show three distinct verifier complaints: precise out-of-range constants, context type in `R0`, and unknown scalar not provably within the accepted domain.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_cgroup_skb.c`
- Purpose: validates readable/writable `__sk_buff` fields and packet access behavior for `cgroup/skb`.
- Important symbols/config: four positive direct context access tests cover packet pointers, metadata, `cb[]`, IP/port fields; negatives cover forbidden fields (`tc_classid`, `data_meta`, `flow_keys`), forbidden write to `napi_id`, and `tstamp` read/write asymmetry.
- Dependencies/integration: uses many `offsetof(struct __sk_buff, ...)` constants; split expectations for privileged vs unprivileged loads appear in some tests.
- Risks/study notes: useful as an allowlist/denylist snapshot for `cgroup/skb` ctx surface. The `tstamp` cases show that read/write permissions are field-specific, not just offset-specific.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_cgroup_storage.c`
- Purpose: checks correct and incorrect use of `bpf_get_local_storage()` with cgroup storage and percpu cgroup storage maps.
- Important symbols/config: maps `cgroup_storage`, `percpu_cgroup_storage`, and control map `map_hash_8b`; each family has one success case plus failures for wrong map type, bogus FD load, out-of-bounds access, negative offset, and non-zero flags.
- Dependencies/integration: uses raw `BPF_RAW_INSN` pseudo-map-FD load for invalid-FD coverage; attached to `cgroup/skb`.
- Risks/study notes: tests helper argument typing and returned map-value bounds together. Unprivileged message differences around leaking address-valued `R2` are also part of the contract.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_const.c`
- Purpose: checks verifier protection of `.rodata` globals against helper-mediated writes, while allowing `.bss` and `.data`.
- Important symbols/config: globals `foo` (`const volatile`), `bar`, `bart`; `tcx1-6` cover `bpf_strtol` and `bpf_check_mtu`; `write_fixed` and `write_dyn` feed `tcx7` and `bprm` to test direct and variable-length writes into rodata.
- Dependencies/integration: uses TC ingress and LSM program types; relies on global-data-to-map lowering done by libbpf/loader.
- Risks/study notes: the verifier sees global sections as map-backed memory with section-specific mutability. The interesting part is that “unknown register” and helper copy paths still preserve the rodata write ban.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_const_or.c`
- Purpose: ensures `|=` on constants preserves constant-ness for verifier reasoning, but does not bypass stack bounds.
- Important symbols/config: four tracepoint programs cover immediate-immediate and reg-immediate OR, each in safe and unsafe sizes for `bpf_probe_read_kernel`.
- Dependencies/integration: hinges on `bpf_probe_read_kernel` size argument checking.
- Risks/study notes: this is a precision regression test for constant folding in the abstract domain. The negative cases prove constant preservation must still feed normal stack bound checks.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_ctx.c`
- Purpose: broad ctx-pointer safety suite: modifying `PTR_TO_CTX`, helper argument rules, narrow/unaligned/padding access, syscall ctx semantics, and no-rewrite ctx program types.
- Important symbols/config: early naked asm cases cover atomic stores into ctx, arithmetic invalidation, helper calls with ctx-or-null. Macros `narrow_load`, `unaligned_access`, `padding_access`, and `no_rewrite_ctx_access` generate many related tests. C helpers in `?syscall` sections validate fixed/variable/unaligned direct access, helper access, kfunc access, U16_MAX limits, and zero-sized memory handling.
- Dependencies/integration: uses `vmlinux.h`, `bpf_testmod_kfunc.h`, many helper/kfunc calls, and multiple program types including syscall, cgroup, tc, kprobe, tracing, netfilter.
- Risks/study notes: this file encodes two distinct verifier models: syscall ctx is memory-like with bounded offset rules, while most classic ctx types reject modified pointers for helper/kfunc memory args. Read it as the central reference for ctx provenance and rewrite policy.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_ctx_ptr_param.c`
- Purpose: tests inference of multi-level pointer parameters in BTF tracing ctx as plain scalar values.
- Important symbols/config: four short programs for `void **`, `void ***`, `struct file **`, and fexit return `struct file **`; expected log says `R2=scalar()`.
- Dependencies/integration: BTF-enabled `fentry`/`fexit` targets with specific prototype shapes.
- Risks/study notes: important nuance is that pointer-to-pointer ctx slots are not promoted to trusted kernel pointers. This is a type-inference regression guard, not a memory access test.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_ctx_sk_msg.c`
- Purpose: validates `sk_msg_md` context field accessibility and direct packet access for `sk_msg`.
- Important symbols/config: positive field reads for family/IPs/ports/size; negatives for 64-bit read of `size`, past-end read, and misaligned read; packet read/write and overlapping-range checks cover `data`/`data_end`.
- Dependencies/integration: uses `offsetof(struct sk_msg_md, ...)`; two tests are oddly attached to `SEC("sk_skb")` while still describing SK_MSG IPv6 field access.
- Risks/study notes: field-size enforcement is strict and context-specific. Packet access cases mirror skb/xdp style verifier reasoning but on `sk_msg_md` packet pointers.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_d_path.c`
- Purpose: ensures `bpf_d_path` helper is allowed only in appropriate tracing contexts.
- Important symbols/config: `d_path_accept` on `fentry/dentry_open` succeeds; identical logic on `fentry/d_path` fails with “helper call is not allowed in probe.”
- Dependencies/integration: uses helper `bpf_d_path` and a simple stack buffer.
- Risks/study notes: same instruction sequence, different attach point, different outcome. Good minimal fixture for helper availability gating by program/attach type.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_default_trusted_ptr.c`
- Purpose: verifies that a specific kfunc returns a default trusted BTF pointer acceptable to another kfunc requiring `KF_TRUSTED_ARGS`.
- Important symbols/config: `test_default_trusted_ptr()` obtains `struct prog_test_member *` from `bpf_kfunc_get_default_trusted_ptr_test()` and passes it to `bpf_kfunc_put_default_trusted_ptr_test()`.
- Dependencies/integration: depends on `bpf_testmod_kfunc.h` test kfuncs and syscall program type.
- Risks/study notes: this is a concise trust-propagation contract test. The returned pointer’s verifier type, not runtime behavior, is the point.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_direct_packet_access.c`
- Purpose: large matrix for verifier packet-range tracking on direct packet access in tc/socket/cgroup_skb contexts.
- Important symbols/config: covers basic bounds checks, writes, comparison direction (`>`, `>=`, `<`, `<=`), double tests, arithmetic on packet/data_end pointers, xadd/spill interactions, branch pruning, subprog propagation, non-linear packet linear-size annotations, and clearing of `AT_PKT_END` after arithmetic.
- Dependencies/integration: uses `__linear_size`, `ETH_HLEN`, helper `bpf_skb_pull_data`, and many `offsetof(__sk_buff, ...)` fields; includes one subprog `reg_pkt_end_in_subprog__1`.
- Risks/study notes: this file is a primary reference for packet-pointer abstract state. Especially notable are the later tests asserting that packet-end-range marks must be invalidated after known-scalar add/sub, preventing stale safety facts.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_direct_stack_access_wraparound.c`
- Purpose: tests rejection of huge positive arithmetic on frame pointer causing 32-bit wraparound/out-of-range stack access.
- Important symbols/config: three simple socket programs differ only in added constants and expected diagnostics.
- Dependencies/integration: no helpers; pure pointer arithmetic validation.
- Risks/study notes: useful for understanding that verifier tracks stack pointer arithmetic in a way that resists integer-wraparound tricks. Error wording changes slightly depending on how far the computed offset drifts.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_div0.c`
- Purpose: checks runtime/verifier semantics for division and modulo by zero in 32-bit and 64-bit ALU ops.
- Important symbols/config: socket tests verify operations preserve preloaded return value `42`; tc tests verify classifer return semantics when `r0` itself is divided/modded by zero or safe divisors.
- Dependencies/integration: no helpers; pure ALU semantics tests.
- Risks/study notes: these are execution-semantics regression tests, not rejection tests: divide/mod-by-zero produces defined BPF results instead of verifier failure. Good companion to overflow tests.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_div_mod_bounds.c`
- Purpose: exhaustive verifier range-tracking tests for signed/unsigned div/mod with constant and zero divisors, including overflow corners.
- Important symbols/config: many `__msg` assertions on verifier log for `udiv*`, `sdiv*`, `umod*`, `smod*` across 32/64-bit widths and dividend sign regimes; uses `INT_MIN` and `LLONG_MIN`.
- Dependencies/integration: depends on helper-generated unknown scalars from `bpf_get_prandom_u32`/`bpf_ktime_get_ns`.
- Risks/study notes: this file is about abstract interpretation precision, not numerical correctness alone. Each test constrains inputs, performs the op, then uses impossible branches to ensure the verifier computed the advertised post-state.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_div_overflow.c`
- Purpose: validates division/modulo overflow behavior for `INT_MIN/-1` and `LLONG_MIN/-1`, especially ensuring JITs use unsigned lowering where needed.
- Important symbols/config: `div32/64_overflow_check_*` and `mod32/64_overflow_check_*` expect non-crashing defined outputs.
- Dependencies/integration: uses `INT_MIN`/`LLONG_MIN`; no helpers.
- Risks/study notes: distinct from `verifier_div_mod_bounds.c`: here the focus is runtime/JIT safety, not verifier scalar bounds. The comment explicitly ties it to avoiding hardware exceptions.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_global_ptr_args.c`
- Purpose: tests global subprog argument tags for trusted, nullable, untrusted, and untrusted-mem BTF pointers.
- Important symbols/config: weak global subprogs such as `subprog_trusted_task_nullable`, `subprog_trusted_task_nonnull`, `subprog_nullable_task_flavor`, `subprog_trusted_destroy`, `subprog_untrusted`, `subprog_void_untrusted`; entry programs check successful trusted propagation, rejection of NULL-or-nullable to nonnull, flavor matching, invalid release of non-refcounted trusted ptrs, tag-combination errors, and conversion between trusted/untrusted domains.
- Dependencies/integration: relies on test kfuncs from `bpf_kfuncs.h`, task ksyms `bpf_task_acquire/release`, CO-RE casts, and BTF task types from `vmlinux.h`.
- Risks/study notes: key distinction is verifier meaning of `__arg_trusted`, `__arg_nullable`, and `__arg_untrusted`. The file also shows that untrusted pointer parameters intentionally relax provenance/type matching compared with trusted ones.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_global_subprogs.c`
- Purpose: broad testbed for global subprogram verification, lazy validation, argument tags, `__arg_ctx`, dynptr passing, syscall-tailcall ctx constraints, and void-return misuse.
- Important symbols/config: `global_bad/good/...` show transitive validation and dead/global call behavior; `subprog_nullable_ptr_bad`, `subprog_nonnull_ptr_good`, `subprog_ctx_tag`, many `__arg_ctx` typed wrappers across raw_tp/tp/kprobe/perf/iter/fentry/lsm/struct_ops/syscall, `syscall_prog_array` for tail-call ctx tests, `subprog_dynptr`, and `foo()` for void-return handling.
- Dependencies/integration: heavy use of `vmlinux.h`, tracing helpers, kfuncs, `err.h`, struct_ops section, dynptr helpers, and various attach types.
- Risks/study notes: this is a central file for how global functions are assumed-valid first and validated on demand. It also documents the special treatment of syscall ctx as a tail-callable memory-like object and the stricter rules for passing modified ctx into global subprogs.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_gotol.c`
- Purpose: tests `gotol` long-jump instruction support where compiler/JIT expose it.
- Important symbols/config: gated by `CAN_USE_GOTOL`; `gotol_small_imm` exercises structured local jumps, `gotol_large_imm` stresses very large jump distances; fallback `dummy_test()` is used otherwise.
- Dependencies/integration: one test uses `bpf_ktime_get_ns`; success expectations differ for unprivileged mode on the large-immediate case.
- Risks/study notes: mostly an ISA/toolchain capability test. If the gate is off, the file intentionally stops being meaningful and just preserves harness shape.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_gotox.c`
- Purpose: tests indirect jump-table based `BPF_JA|BPF_X` (“gotox”) verification rules.
- Important symbols/config: macros build `.jumptables` sections and programs for valid reserved fields, missing jump tables, wrong target register type, invalid read sizes, misalignment, OOB accesses, write prohibition, use from different registers, subprog-boundary checks, and duplicate jump-table entries.
- Dependencies/integration: arch-gated to x86/arm64/powerpc; uses raw instruction injection via `BPF_RAW_INSN` and special `.jumptables` sections.
- Risks/study notes: the verifier treats jump tables as read-only instruction arrays with strict 8-byte aligned loads and subprog-local target constraints. This file is ABI/tooling-relevant because it depends on section layout and loader interpretation, not just instruction semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_helper_access_var_len.c`
- Purpose: verifies helper memory-argument validation when length is variable, for stack, map values, packet data, and NULL-vs-non-NULL memory.
- Important symbols/config: maps `map_hash_48b`, `map_hash_8b`, `map_ringbuf`; many tests bound a dynamic length via `&=`, signed/unsigned jumps, or explicit comparisons before calling helpers like `bpf_probe_read_kernel`, `bpf_ringbuf_output`, and `bpf_csum_diff`.
- Dependencies/integration: exercises helper prototypes with `ARG_CONST_SIZE`, `ARG_CONST_SIZE_OR_ZERO`, and `ARG_PTR_TO_MEM_OR_NULL`-style semantics.
- Risks/study notes: main verifier themes are proving non-negative bounded lengths, ensuring fully initialized stack slices in unprivileged mode, and allowing zero-sized accesses only for helpers that explicitly permit them. Good file for studying length refinement patterns that the verifier understands.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_helper_packet_access.c`
- Purpose: tests passing packet pointers into helpers, including required range proofs and helper suitability.
- Important symbols/config: XDP tests 1-5 and TC tests 6-21 cover checked/unchecked packet pointers, variable offsets, bad ranges, unsuitable helpers (`bpf_skb_store_bytes`, `bpf_skb_load_bytes`), suitable helper `bpf_csum_diff`, and packet-end misuse.
- Dependencies/integration: uses XDP and TC ctx packet fields plus map helpers for a neutral packet-consuming helper call.
- Risks/study notes: unlike direct packet access tests, this file focuses on helper argument acceptance for `PTR_TO_PACKET`. Helper prototype matters: some helpers are forbidden to receive packet pointers even when bounds are proven.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_helper_restricted.c`
- Purpose: confirms certain helpers are disallowed in tracing-style program types.
- Important symbols/config: `bpf_ktime_get_coarse_ns` is rejected in kprobe/tracepoint/perf_event/raw_tracepoint; `bpf_spin_lock` is similarly rejected, using `map_spin_lock` to obtain a valid lock-bearing map value first.
- Dependencies/integration: depends on array map with embedded `struct bpf_spin_lock`.
- Risks/study notes: negative coverage isolates program-type helper whitelist enforcement, not argument checking. Useful quick reference for “tracing progs cannot use bpf_spin_lock yet”.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_helper_value_access.c`
- Purpose: validates helper access to map values and adjusted map-value pointers with constant and variable offsets.
- Important symbols/config: maps `map_hash_16b`, `map_hash_48b`, `map_hash_8b`; tests cover full/partial/zero/out-of-bounds ranges for helper reads, adjusted pointers into subfields (`test_val.foo`, `other_val.bar`), variable offset boundedness, and map helper calls taking map-value pointers as keys/values.
- Dependencies/integration: primarily uses `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_probe_read_kernel`, and `bpf_trace_printk`.
- Risks/study notes: this is the map-value analogue of variable-length/ctx-memory tests. The verifier must track both base object size and any fixed/variable pointer adjustment before validating helper memory args.

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_int_ptr.c`
- Purpose: tests helper argument validation for “pointer to long” out-parameters, using `bpf_strtoul`.
- Important symbols/config: cases cover uninitialized, half-uninitialized, misaligned, undersized, and fully initialized stack slots passed as result pointer.
- Dependencies/integration: attached to `socket` and `cgroup/sysctl`; only helper used is `bpf_strtoul`.
- Risks/study notes: verifier cares about alignment and available writable size more than prior initialization for helper-written out params. The contrasting half-initialized success vs undersized/misaligned failures makes the calling convention explicit.
