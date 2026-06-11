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
