# Research: sources/bpf-next/kernel/bpf/verifier.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/kernel/bpf/verifier.c`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/kernel/bpf/verifier.c/chunk-a5a4fe527723-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/kernel/bpf/verifier.c/chunk-a5a4fe527723-00002-of-00003_research.md` |
| 3 | 524288-590489 | `Docs/researches/chunks/sources/bpf-next/kernel/bpf/verifier.c/chunk-a5a4fe527723-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a5a4fe527723-00001-of-00003`

## `sources/bpf-next/kernel/bpf/verifier.c`

**Purpose:**  
This chunk implements large parts of the Linux eBPF verifier: register/stack state tracking, helper/kfunc argument validation, memory access safety, dynptr/iterator/lock/reference lifetime tracking, subprogram discovery, kfunc metadata resolution, and stack-depth analysis. It is the core static analyzer that decides whether BPF bytecode is safe before load/JIT.

**Important symbols/configuration:**

- `bpf_verifier_ops[]`: maps `BPF_PROG_TYPE` entries from `<linux/bpf_types.h>` to verifier ops.
- `struct bpf_verifier_stack_elem`: DFS worklist element containing verifier state, instruction indices, and log rollback position.
- Complexity limits: `BPF_COMPLEXITY_LIMIT_JMP_SEQ`, `BPF_COMPLEXITY_LIMIT_STATES`.
- Stack/object constants: `BPF_GLOBAL_PERCPU_MA_MAX_SIZE`, `BPF_PRIV_STACK_MIN_SIZE`.
- Reference/lifetime helpers: `acquire_reference()`, `release_reference_state()`, `release_lock_state()`, `release_irq_state()`.
- Register state helpers: `mark_reg_unknown()`, `bpf_mark_reg_not_init()`, `mark_ptr_not_null_reg()`, `reg_bounds_sync()`.
- Special stack object support:
  - dynptr: `mark_stack_slots_dynptr()`, `unmark_stack_slots_dynptr()`, `process_dynptr_func()`
  - iterator: `mark_stack_slots_iter()`, `process_iter_arg()`, `process_iter_next_call()`
  - IRQ flag: `mark_stack_slot_irq_flag()`, `unmark_stack_slot_irq_flag()`
- Subprogram/kfunc handling:
  - `add_subprog_and_kfunc()`
  - `check_subprogs()`
  - `sort_subprogs_topo()`
  - `bpf_add_kfunc_call()`
  - `fetch_kfunc_meta()`
- Memory validation:
  - `check_mem_access()`
  - `check_stack_read/write_*()`
  - `check_map_access()`
  - `check_packet_access()`
  - `check_ctx_access()`
  - `check_ptr_to_btf_access()`
- Helper argument validation:
  - `check_func_arg()`
  - `check_reg_type()`
  - `check_func_arg_reg_off()`
  - `check_mem_size_reg()`

**Dependencies:**  
This file depends heavily on kernel BPF internals: `struct bpf_verifier_env`, `bpf_reg_state`, `bpf_func_state`, `bpf_map`, BTF APIs, verifier logging, JIT capability helpers, map ops, kfunc descriptors, and architecture/JIT support checks. It also uses kernel allocation/copy helpers, `sort()`, `bsearch()`, BTF ID sets, kallsyms, module references, and networking types when enabled by config.

**Integration role:**  
The code sits between userspace-loaded BPF bytecode and kernel execution. It builds and mutates verifier states while walking instructions, records auxiliary data for later rewrites/JIT decisions, validates helper and kfunc calls against prototypes, checks map/helper compatibility, and computes stack/private-stack requirements. It also feeds verifier logs and per-instruction aux metadata used by later verifier/JIT phases.

**Risks and sensitive areas:**

- Stack object lifetime is subtle: dynptr, iter, IRQ flag, spill, poison, zero, and misc states share the same stack model.
- Reference ordering matters, especially IRQ state, where `refs` behaves stack-like and must preserve order.
- Pointer trust flags (`PTR_TRUSTED`, `PTR_UNTRUSTED`, `MEM_RCU`, `MEM_ALLOC`, `NON_OWN_REF`) are security-critical.
- Variable-offset stack and memory access paths are intentionally conservative; weakening these checks risks leaks or unsafe speculative behavior.
- Kfunc handling depends on BTF correctness, module lifetime refs, GPL/JIT requirements, and kallsyms lookup.
- Iterator convergence uses widening of imprecise scalars; this is a pragmatic verifier heuristic and can reject some safe programs.
- Map kptr/uptr access has strict direct-access, alignment, size, and type-matching rules.

**Study notes:**

- Read register state transitions first: `mark_reg_*`, `reg_bounds_sync()`, and `check_reg_arg()` explain how the verifier models values.
- Then study memory access dispatch in `check_mem_access()`, since most verifier safety policy funnels through it.
- Dynptr/iterator logic is stack-state driven; understanding `spi`, `slot_type`, and `spilled_ptr` is essential.
- Helper validation is prototype-driven: `compatible_reg_types[]`, `check_reg_type()`, and `check_func_arg()` encode most ABI-facing helper constraints.
- BTF-based pointer walking in `check_ptr_to_btf_access()` is central for modern kfunc and kernel-struct access policy.
- Subprogram checks combine CFG legality, call graph ordering, recursion rejection, stack-depth limits, tail-call constraints, and async/exception callback rules.

### Chunk 2: `chunk-a5a4fe527723-00002-of-00003`

## `sources/bpf-next/kernel/bpf/verifier.c`

Partial chunk of the eBPF verifier core. This section covers helper/kfunc validation, subprogram and callback call setup, register/reference lifetime tracking, pointer arithmetic, scalar range propagation, branch refinement, return-code checks, fastcall metadata detection, and the main instruction verification loop.

**Purpose:** enforce verifier safety rules for BPF programs at instruction level: valid helper/kfunc calls, safe pointer use, no reference/resource leaks, bounded stack/map/packet access, valid control flow, and return values compatible with program type.

**Important symbols/configuration:**
- Helper validation: `check_func_proto()`, `check_helper_call()`, `bpf_get_helper_proto()`, `record_func_map()`, `record_func_key()`.
- Subprogram/callback flow: `setup_func_entry()`, `check_func_call()`, `push_callback_call()`, `prepare_func_exit()`.
- Callback argument setup: map iteration, loop, timer/workqueue/task work, find_vma, user ringbuf, rbtree add.
- Kfunc validation: `bpf_fetch_kfunc_arg_meta()`, `check_kfunc_args()`, `check_kfunc_call()`, `check_special_kfunc()`.
- Special kfunc registry: `special_kfunc_list`, gated by `CONFIG_NET`, `CONFIG_CGROUPS`, `CONFIG_BPF_EVENTS`, `CONFIG_BPF_LSM`.
- Pointer/resource state: `release_reference()`, `check_reference_leak()`, `check_resource_leak()`, `ref_set_non_owning()`, `ref_convert_owning_non_owning()`.
- Arithmetic/range engine: `adjust_ptr_min_max_vals()`, `adjust_scalar_min_max_vals()`, `check_alu_op()`, scalar min/max helpers, `scalar_byte_swap()`.
- Speculation hardening: `sanitize_ptr_alu()`, `sanitize_val_alu()`, `sanitize_speculative_path()`, `sanitize_check_bounds()`.
- Branch refinement: `is_branch_taken()`, `regs_refine_cond_op()`, `check_cond_jmp_op()`, packet range helpers.
- Main verifier loop: `do_check_insn()` dispatches by BPF class; `do_check()` drives state exploration, pruning, logging, offload verification, speculative exits, and stack popping.
- ABI/binary-tooling relevant: `bpf_get_call_summary()`, `mark_fastcall_pattern_for_call()`, `mark_fastcall_patterns()` model LLVM `bpf_fastcall` spill/fill contracts.

**Dependencies and integration role:** this code is tightly integrated with verifier state structures (`bpf_verifier_env`, `bpf_verifier_state`, `bpf_func_state`, `bpf_reg_state`), BTF type metadata, map metadata/ops, JIT capability queries, program attach type, kernel config gates, and security capability checks. It feeds auxiliary instruction metadata (`insn_aux_data`) used later for fixups, speculation barriers, map/key specialization, kfunc handling, fastcall rewrite, stack argument allocation, and JIT behavior.

**Behavioral highlights:**
- Helper calls validate prototype consistency, GPL/allowed flags, sleepability, argument types, stack writes, map compatibility, return register typing, acquired/released references, packet-data invalidation, and special helper semantics.
- Kfunc calls derive argument meaning from BTF plus suffix conventions such as `__sz`, `__szk`, `__k`, `__map`, `__alloc`, `__uninit`, `__nullable`, `__str`, and `__irq_flag`.
- Lock, RCU, preempt, IRQ, resource spin lock, and callback contexts restrict which helpers/kfuncs may run.
- Graph APIs for list/rbtree nodes require matching embedded fields, constant offsets, proper ownership/non-ownership transitions, and appropriate lock protection.
- Scalar and pointer arithmetic maintain signed/unsigned 32-bit and 64-bit bounds plus `tnum` masks; unsafe pointer math and mixed pointer operations are rejected.
- Conditional jumps refine both true and false branch register states and can prove branches dead when bounds become impossible.
- Packet pointer comparisons establish safe packet ranges and mark pointers at or beyond packet end.
- Return checking is program-type specific and includes void-return handling, LSM/cgroup ranges, struct_ops pointer returns, async callback return ranges, and pointer leak rejection.

**Risks and sharp edges:**
- Soundness depends on precise consistency between BTF metadata, helper/kfunc prototypes, register state, and auxiliary metadata.
- Reference release paths are subtle, especially `kptr_xchg`, dynptr release, owning-to-non-owning graph insertion, RCU conversion, and async callbacks.
- Speculation hardening depends on matching ALU sanitation state across paths; mismatched pointer limits or unsupported pointer types reject programs.
- Kfunc argument suffixes are effectively an ABI between BTF-declared prototypes and verifier policy; misannotation can produce rejection or unsafe assumptions.
- Fastcall spill/fill detection is pattern-sensitive and relies on stack offsets being reserved exclusively for compiler-generated compatibility spills.
- The chunk ends mid-`__add_used_btf()`, so used-BTF/module lifetime handling is only partially visible here.

**Study notes:** read this chunk around three flows: helper call verification (`check_helper_call()`), kfunc verification (`check_kfunc_call()` plus `check_kfunc_args()`), and instruction execution (`do_check_insn()`/`do_check()`). Then study arithmetic/branch refinement separately, because verifier safety largely comes from preserving correct abstract register state across ALU ops, comparisons, calls, and exits.

### Chunk 3: `chunk-a5a4fe527723-00003-of-00003`

## `sources/bpf-next/kernel/bpf/verifier.c`

Partial view of the BPF verifier’s late front-end validation, attach-target validation, kfunc fixup, and top-level `bpf_check()` pipeline. This chunk is verifier core code: it validates instruction encodings, resolves pseudo immediates into kernel/map/BTF pointers, records resource references, verifies attach targets, runs control/data-flow passes, performs final instruction rewrites, and transfers verified resource ownership into `bpf_prog_aux`.

Important symbols and flow:

- `check_pseudo_btf_id()` / `__check_pseudo_btf_id()` resolve `BPF_PSEUDO_BTF_ID` `ldimm64` references to kernel symbol addresses via BTF and kallsyms. They classify resolved objects as `PTR_TO_MEM`, `PTR_TO_BTF_ID`, `MEM_PERCPU`, or read-only memory depending on BTF kind and datasec membership.
- `check_map_prog_compatibility()` centralizes map/program compatibility checks: exclusive program hash, spinlock/list/rbtree restrictions for tracing/socket filters, offload device matching, sleepable-program map allowlist, cgroup storage uniqueness, and arena restrictions.
- `__add_used_map()`, `add_used_map()`, `__add_used_btf()`, and `process_fd_array()` maintain verifier-owned references to maps/BTFs used by the program.
- `check_alu_fields()`, `check_jmp_fields()`, and `check_insn_fields()` enforce reserved-field rules for BPF instruction encodings before deeper verification.
- `check_and_resolve_insns()` is a major normalization pass. It validates registers/opcodes, rewrites map FDs/map indices/map-value pseudo loads into kernel addresses, resolves BTF IDs, records aux metadata, and rejects malformed `ldimm64` pairs.
- `sanitize_dead_code()` replaces verifier-unseen instructions with `ja -1` traps for unprivileged programs; privileged programs instead go through dead-code optimization passes.
- `do_check_common()`, `do_check_main()`, and `do_check_subprogs()` initialize verifier state and run `do_check()` for the main program and reachable global subprograms. They also prepare BTF-based function arguments and special-case exception callbacks.
- `check_struct_ops_btf_id()` validates struct_ops attachment: GPL license, attach BTF/module lifetime, supported member, private-stack support, refcounted argument restrictions, and ctx argument metadata.
- `bpf_check_attach_target()` validates tracing/ext/LSM attach targets against BTF, target BPF programs, syscall/security/error-injection constraints, sleepability, modify-return eligibility, and trampoline metadata.
- `check_attach_btf_id()` wraps attach validation for syscall, struct_ops, tracing, LSM, and extension programs, then creates/records a trampoline where needed.
- `specialize_kfunc()` and `bpf_fixup_kfunc_call()` rewrite or inline selected kfunc calls based on program context, attach type, sleepability, device binding, collection metadata, object allocation/drop metadata, and fsession helpers.
- `bpf_check()` is the top-level verifier entry point in this chunk. It allocates `bpf_verifier_env`, initializes logging and aux data, processes fd arrays, runs BTF/subprog/CFG/liveness/SCC/register-analysis passes, verifies main and global subprograms, applies fixups/optimizations, records used maps/BTFs, selects runtime/JIT, and releases resources on error.

Visible dependencies and configuration gates:

- Heavy reliance on BTF APIs: `btf_type_by_id`, `btf_type_is_func`, `btf_type_is_var`, `btf_distill_func_proto`, `btf_resolve_size`, `btf_try_get_module`, `btf_kfunc_is_modify_return`.
- Kernel symbol and module resolution through `kallsyms_lookup_name`, `find_kallsyms_symbol_value`, `module_put`, and BTF module references.
- BPF map/program infrastructure: `bpf_map`, `bpf_prog`, `bpf_prog_aux`, map ops, offload helpers, cgroup storage, arena maps, insn arrays, trampolines, and verifier ops.
- Conditional behavior under `CONFIG_FUNCTION_ERROR_INJECTION`, architecture-specific syscall prefixes, SMP/preemption/RCU config, KUnit/modules/x86 config, and BTF availability via `CONFIG_DEBUG_INFO_BTF`.
- JIT capabilities gate several features: arena maps, extension programs, private stack, fsession, far kfunc calls, and zext handling.

Integration role:

This chunk sits at the boundary between user-provided BPF bytecode and executable kernel/JIT program state. It converts external references such as FDs, fd-array indices, BTF IDs, attach BTF IDs, and kfunc IDs into internal verifier/runtime metadata. It also owns important lifetime transitions: temporary verifier references become `prog->aux->used_maps` / `used_btfs` on success, while failed verification releases maps, BTFs, modules, insn arrays, state tables, and logs.

Risks and sharp edges:

- Resource lifetime is delicate. Many paths acquire map, BTF, module, trampoline, and aux references; error exits must preserve original verifier errors while still releasing partially initialized state.
- Pseudo instruction rewriting is security-sensitive. Incorrect validation of `ldimm64` pairs, reserved fields, map value offsets, or BTF symbol resolution could expose kernel pointers or accept malformed bytecode.
- Sleepability checks are spread across map compatibility, attach-target checks, kfunc specialization, and program-type checks. Missing one can allow blocking behavior in non-sleepable contexts or reject valid programs.
- Attach validation has many special cases: BPF-to-BPF attach, extension replacement, fentry/fexit/fsession, raw tracepoints, LSM, syscall names, error injection, denylisted functions, and noreturn functions.
- `bpf_check()` ordering matters. Several later passes assume earlier normalization, BTF checks, CFG/postorder/liveness/SCC computation, and attach metadata have already succeeded.

Study notes:

- Read `bpf_check()` first as the pass ordering map, then inspect each called helper in order.
- Track ownership separately from validation: `used_maps`, `used_btfs`, `attach_btf_mod`, `dst_trampoline`, and `insn_aux_data` each have different success/error lifetimes.
- Pay special attention to `insn_aux_data`; this chunk uses it to carry map indexes, BTF variable metadata, original indexes, kfunc metadata, dead-code visibility, and later rewrite hints.
- The verifier distinguishes acceptance-time normalization from final runtime rewriting: pseudo loads are resolved early, but `convert_pseudo_ld_imm64()` only clears pseudo source registers after success.
- Attach and kfunc logic are tightly coupled to BTF IDs, so malformed or missing BTF is often handled as verifier rejection rather than fallback behavior.
