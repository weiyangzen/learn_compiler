# Chunk Research: chunk_44af08bea403_0001

Source: `sources/linux/kernel/bpf/verifier.c`  
Line range: 1-8670

## Scope And Role

This chunk is the opening half of the Linux eBPF verifier implementation. It establishes the verifier's core state model and a large portion of the static analysis engine used by later instruction-walking code. The code here covers verifier logging, register and stack state initialization/copying, reference/lock/IRQ resource tracking, subprogram and kfunc discovery, scalar bounds propagation, stack spill/fill tracking, direct memory access validation, special BTF/kptr/RCU trust handling, dynptr/iterator/IRQ stack-object lifecycle checks, and the beginning of helper argument validation.

The chunk stops inside `check_func_arg()`, immediately after entering the `ARG_PTR_TO_SPIN_LOCK` case and before the `BPF_FUNC_spin_unlock` branch body. Helper-call checking, return-value modeling, BPF-to-BPF calls, kfunc call checking, instruction simulation, CFG verification, and top-level `bpf_check()` orchestration are expected in later chunks.

## APIs And Entry Points Visible In This Chunk

- Global verifier tables/state:
  - `bpf_verifier_ops[]` maps `BPF_PROG_TYPE()` entries from `linux/bpf_types.h` to program-type verifier ops.
  - `bpf_global_percpu_ma` and `bpf_global_percpu_ma_set` declare global percpu allocator state.
  - `btf_vmlinux` is the global kernel BTF handle used by BTF/kfunc validation.
  - `bpf_verifier_lock` and `bpf_percpu_ma_lock` serialize verifier/percpu allocator operations.
- Exported or externally visible helpers in this chunk:
  - `bpf_subprog_is_global()`, `bpf_mark_subprog_exc_cb()`, `bpf_is_sync_callback_calling_insn()`, `bpf_is_async_callback_calling_insn()`, `bpf_is_may_goto_insn()`.
  - `bpf_free_verifier_state()`, `bpf_copy_verifier_state()`, `bpf_explored_state()`, `bpf_free_backedges()`.
  - `bpf_is_reg64()`, `bpf_verbose_insn()`, `bpf_bt_sync_linked_regs()`, `mark_chain_precision()`, `bpf_mark_reg_unknown_imprecise()`, `bpf_mark_reg_not_init()`.
  - Subprogram/kfunc helpers: `bpf_find_containing_subprog()`, `bpf_find_subprog()`, `bpf_get_kfunc_addr()`, `bpf_free_kfunc_btf_tab()`, `bpf_add_kfunc_call()`, `bpf_prog_has_kfunc_call()`.
  - `bpf_map_is_rdonly()` is used by map-value access and constant-string handling.
- Important static APIs:
  - State stack: `push_stack()`, `pop_stack()`, `push_async_cb()`, `copy_func_state()`, `grow_stack_state()`, `copy_reference_state()`, `resize_reference_state()`.
  - Resource tracking: `acquire_reference()`, `release_reference_state()`, `find_reference_state()`, `acquire_lock_state()`, `release_lock_state()`, `find_lock_state()`, `acquire_irq_state()`, `release_irq_state()`.
  - Subprogram/kfunc setup: `add_subprog()`, `add_subprog_and_kfunc()`, `check_subprogs()`, `sort_subprogs_topo()`, `check_max_stack_depth()`.
  - Register modeling: `__mark_reg_known()`, `__mark_reg_const_zero()`, `mark_ptr_not_null_reg()`, `reg_bounds_sync()`, many `deduce_bounds_*()` functions, `mark_btf_ld_reg()`, `init_reg_state()`, `init_func_state()`.
  - Stack/memory validation: `check_stack_write()`, `check_stack_read()`, `check_stack_range_initialized()`, `check_mem_access()`, `check_load_mem()`, `check_store_reg()`, `check_atomic()`, `check_helper_mem_access()`.
  - BTF/kptr/trust validation: `check_ptr_to_btf_access()`, `check_ptr_to_map_access()`, `check_map_kptr_access()`, `map_kptr_match_type()`, `btf_ld_kptr_type()`, `is_trusted_reg()`, `in_rcu_cs()`.
  - Special object lifecycle: `process_spin_lock()`, `process_timer_func()`, `process_kptr_func()`, `process_dynptr_func()`, `process_iter_arg()`, `process_iter_next_call()`, IRQ flag mark/unmark helpers.
  - Helper argument checking begins with `check_reg_type()`, `check_func_arg_reg_off()`, `check_reg_const_str()`, `get_constant_map_key()`, and partial `check_func_arg()`.

## Control Flow

- The file starts with a long verifier design comment describing two-phase verification: structural/CFG validation, then path-sensitive instruction simulation with register and stack state updates.
- Subprogram discovery flow:
  - `add_subprog_and_kfunc()` adds main subprogram at offset 0, scans all instructions for BPF-to-BPF calls, pseudo function references, and pseudo kfunc calls, requires capability for such calls, records kfunc descriptors, discovers BTF-declared exception callbacks, and appends a fake end subprogram.
  - `check_subprogs()` validates that jumps do not leave their containing subprogram, records tail-call and legacy `LD_ABS/LD_IND` usage, and requires each subprogram to end in `exit` or unconditional jump.
  - `sort_subprogs_topo()` walks reachable instruction postorder per subprogram to produce a leaf-first topological order and rejects recursive pseudo calls.
  - `check_max_stack_depth()` walks call graphs from main and async callbacks, accounts for private-stack support, tail-call interactions, exception-callback restrictions, and `MAX_CALL_FRAMES`/`MAX_BPF_STACK` limits.
- State exploration flow:
  - Branch states are cloned with `push_stack()` and restored with `pop_stack()`, preserving verifier log positions for speculative paths.
  - `push_async_cb()` creates a fresh verifier state for async callbacks rather than copying the caller state.
  - Explored states are hashed by instruction index and callsite for pruning/loop handling.
- Register and scalar flow:
  - Register state is initialized as `NOT_INIT`, with frame pointer `R10` set to `PTR_TO_STACK`.
  - Source/destination register validation in `__check_reg_arg()` handles unreadable registers, read-only frame pointer, caller-saved clobbering, and ALU32 zero-extension tracking.
  - Scalar range logic uses signed/unsigned 32-bit and 64-bit bounds plus `tnum`; sync/deduction functions refine or reset bounds and run sanity checks.
  - Precision tracking uses jump history and linked-register packing so later backtracking can force exact scalar values when needed.
- Stack flow:
  - Fixed-offset stack writes can save scalar/pointer register state as spills, mark zero slots, destroy dynptrs, scrub special slots, and set nospec metadata when stack content could create Spectre risk.
  - Variable-offset stack writes/reads use conservative range marking and initialization checks rather than exact spill/fill restoration.
  - Reads from spilled scalar or pointer slots restore register state when safe; partial pointer reads are rejected for unprivileged callers.
  - `check_stack_range_initialized()` is the shared helper/kfunc stack-buffer validator and can operate in raw/uninitialized output mode for selected helper arguments.
- Memory access flow:
  - `check_mem_access()` dispatches by base pointer type: map key/value, `PTR_TO_MEM`, context, stack, packet, flow keys, sockets, tracepoint buffers, BTF IDs, map pointer structs, generic buffers, and arena pointers.
  - Each path validates alignment, fixed/variable offsets, min/max bounds, mutability, pointer-leak restrictions, and updates destination register type/bounds on reads.
  - Atomic memory instructions are split into read-modify-write, acquire-load, and release-store forms; unsupported sizes/opcodes and pointer leaks into memory are rejected.
- Special object flow:
  - Dynptr setup validates stack slot alignment, writes 16 bytes, marks two stack slots, assigns IDs, acquires references for refcounted dynptr types, and invalidates slices/clones on destruction.
  - Iterators are stack objects with reference IDs and BTF identity. `process_iter_next_call()` forks verifier state to model NULL and non-NULL iterator returns and widens imprecise scalars to prove loop convergence.
  - IRQ flags are stack-tracked single-slot objects that acquire an IRQ reference and enforce restore ordering through `active_irq_id`.
  - Spin/res locks use reference-state entries and `active_lock_id`/`active_lock_ptr` to prevent double locking and out-of-order unlock.
- Helper argument flow:
  - `check_func_arg()` reads the appropriate argument register, rejects pointer leaks for `ARG_ANYTHING`, resolves map-value argument types, checks compatible register classes and BTF IDs, validates offsets, records release/ref metadata, and begins the per-argument-kind switch.
  - Visible switch cases handle const map pointer consistency, map key/value memory validation, percpu BTF return metadata, and the start of spin-lock helper processing.

## State And Data Models

- `struct bpf_verifier_stack_elem` is the DFS work stack node containing a full `bpf_verifier_state`, target instruction, previous instruction, next pointer, and saved log position.
- `struct bpf_call_arg_meta` accumulates helper-call metadata: map descriptor, raw memory mode, packet access permission, release register, memory sizes, max size bounds, reference IDs, dynptr IDs, BTF return info, kptr field, and constant map key.
- `struct bpf_kfunc_meta`, `struct bpf_kfunc_btf`, and `struct bpf_kfunc_btf_tab` model kfunc BTF/prototype/flag/module resolution.
- Verifier state tracks:
  - Current frame array, current frame index, branch counts, parent state, instruction history, callback/may-goto depth, sleepable state.
  - `refs[]` entries for pointer references, locks, res locks, IRQ state, and active lock/IRQ summary fields.
  - Per-function register array and dynamically grown stack slots.
- Register state tracks:
  - Type and modifiers such as `PTR_MAYBE_NULL`, `PTR_UNTRUSTED`, `PTR_TRUSTED`, `MEM_RCU`, `MEM_ALLOC`, `MEM_PERCPU`, `MEM_RDONLY`, dynptr type flags, and non-owning refs.
  - Fixed offset, `tnum` variable offset, signed/unsigned min/max bounds for 64-bit and 32-bit views.
  - Pointer backing metadata: map pointer/UID, BTF and BTF ID, mem size, dynptr/iterator/IRQ substate, `id`, `ref_obj_id`, precision, frame number, and subregister-def index.
- Stack slot state uses byte-level `slot_type` values including invalid, poison, misc, zero, spill, dynptr, iterator, and IRQ flag. Special stack objects occupy whole slots and have paired spilled register metadata.
- Program auxiliary state is updated for max packet/context/tracepoint/buffer accesses, kfunc descriptor tables, subprogram info, tail-call reachability, and JIT private-stack use.

## Dependencies

- Kernel BPF core headers and helpers: `linux/bpf.h`, `linux/bpf_verifier.h`, `linux/filter.h`, `linux/bpf-cgroup.h`, `linux/bpf_lsm.h`, `linux/bpf_mem_alloc.h`, `net/xdp.h`.
- BTF and kfunc support: `linux/btf.h`, `uapi/linux/btf.h`, `btf_*()` helpers, `BTF_ID*` macros, vmlinux/module BTF lookup, `btf_kfunc_flags()`, `btf_distill_func_proto()`.
- Map and program operations: `struct bpf_map`, `map->ops`, `map_direct_value_addr`, `bpf_map_flags_to_cap()`, program-type verifier ops such as `is_valid_access`, `convert_ctx_access`, and `btf_struct_access`.
- Verifier support utilities outside this chunk include `reg_type_str()`, `type_is_*()` helpers, `bpf_func()`, `cur_regs()`, `subprog_info()`, `mark_*_scratched()`, `bpf_push_jmp_history()`, `bpf_mark_chain_precision()`, `verbose_linfo()`, `verifier_bug()`, and CFG/postorder state.
- External subsystems used for access validation include socket access helpers, LSM return ranges, kptr/BTF record helpers, map field metadata, JIT feature checks, module refcounting, kallsyms lookup, and architecture atomic/private-stack support.

## Risks And Edge Cases

- This chunk is security-critical: incorrect pointer-type transitions, offset checks, or stack initialization checks can permit kernel memory disclosure, arbitrary writes, or unsafe helper/kfunc invocation.
- Pointer leak controls are spread across memory writes, helper arguments, atomic operations, stack reads, and BTF access. New pointer types must be audited across all dispatch switches.
- Stack handling is subtle because byte-level slots can represent spills, zeroes, poison, dynptrs, iterators, and IRQ flags. Partial writes deliberately destroy special state; missed destruction can leave stale references or invalid aliases.
- Refcounted dynptr and iterator handling relies on `ref_obj_id` consistency. Overwriting referenced dynptrs is only allowed when another clone with the same reference remains, which is easy to break if new clone/release paths are added elsewhere.
- Lock and IRQ state enforce ordering using compact active IDs/pointers and the refs array. Out-of-order release logic depends on preserving refs order for IRQ states.
- Scalar bounds and tnum propagation have many corner cases around signed/unsigned conversion, 32-bit subregister writes, constant spills/fills, and precision backtracking. Over-pruning can accept unsafe programs; over-widening can reject safe ones.
- Iterator loop convergence is intentionally heuristic. It may reject safe programs that require imprecise scalar distinctions across iterations, and it relies on iterator implementations guaranteeing eventual stable NULL.
- BTF trust/RCU decisions are policy-heavy and partly allowlist based until compiler type-tag support is available. Misclassified trusted/RCU fields can affect helper/kfunc safety.
- Kfunc setup depends on BTF FDs, module lifetimes, kallsyms, GPL/JIT support, and sorted descriptor tables. Error deferral for `func_id == 0` means later dead-code elimination/checking must catch invalid surviving calls.
- The chunk contains multiple privileged/unprivileged branches (`allow_ptr_leaks`, `bpf_capable`, `bypass_spec_v1/v4`, `allow_uninit_stack`). Any caller that sets these incorrectly changes verifier acceptance substantially.

## Unresolved Cross-Chunk References

- `check_func_arg()` is incomplete at the line cutoff. The rest of its switch, helper-specific side effects, and return behavior continue in the next chunk.
- Forward declarations defined later include `release_reference_nomark()`, `release_reference()`, `invalidate_non_owning_refs()`, `in_rbtree_lock_required_cb()`, `ref_set_non_owning()`, `in_sleepable_context()`, `non_sleepable_context_description()`, `can_elide_value_nullness()`, `is_*_callback_calling_kfunc()`, `is_bpf_throw_kfunc()`, `is_bpf_wq_set_callback_kfunc()`, and `is_task_work_add_kfunc()`.
- Main verifier orchestration is not visible here: `bpf_check()`, CFG construction, instruction loop, conditional branch refinement, helper-call execution, kfunc argument checking, subprogram call setup/exit, pruning, dead-code elimination, and final JIT/fixup preparation must be covered by later chunks.
- Several helper functions/macros used throughout are external to this file or later in it: register type formatting, BTF record matching, packet pointer refinement, state equivalence/pruning, Spectre sanitization, map compatibility checks, kfunc special lists, and actual release/reference invalidation behavior.
- The top-level comment mentions first-pass DAG checks and path descent limits, but the implementation for graph traversal and instruction-processing limits is not in this chunk.
