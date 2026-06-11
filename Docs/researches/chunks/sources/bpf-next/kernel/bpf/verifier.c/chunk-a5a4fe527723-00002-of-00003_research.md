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
