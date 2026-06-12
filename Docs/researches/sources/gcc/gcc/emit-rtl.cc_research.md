# Research: sources/gcc/gcc/emit-rtl.cc

## Purpose
`emit-rtl.cc` is GCC's central RTL construction and mutation implementation for the expander and later RTL-oriented passes. Within this file, the compiler interns common RTL constants, initializes per-target and per-function RTL state, manages pseudo-register metadata, computes and mutates `MEM` attributes, rewrites addresses, duplicates instructions safely, and emits helper RTL objects such as vector constants and reloadable memory references.

## Important APIs/data structures
- Global RTL state includes `x_rtl`, `regno_reg_rtx`, `const_tiny_rtx`, `const_int_rtx`, `pc_rtx`, `ret_rtx`, `simple_return_rtx`, and per-kind hash tables such as `const_int_htab`, `const_wide_int_htab`, `const_poly_int_htab`, `const_double_htab`, `const_fixed_htab`, and `reg_attrs_htab`.
- `mem_attrs_eq_p` and the internal `set_mem_attrs` routine define the file's canonical equality and uniquing behavior for `mem_attrs`.
- Constant builders include `gen_rtx_CONST_INT`, `gen_int_mode`, `const_double_from_real_value`, `const_fixed_from_fixed_value`, `immed_wide_int_const`, and vector helpers such as `gen_const_vec_duplicate`, `gen_vec_duplicate`, `gen_const_vec_series`, and `gen_vec_series`.
- Register metadata helpers include `adjust_reg_mode`, `set_reg_attrs_from_value`, `set_reg_attrs_for_parm`, `set_reg_attrs_for_decl_rtl`, and `set_decl_incoming_rtl`.
- Memory-reference helpers include `mem_expr_equal_p`, `get_mem_align_offset`, `set_mem_attributes_minus_bitpos`, `set_mem_attributes`, `set_mem_alias_set`, `set_mem_addr_space`, `set_mem_align`, `set_mem_expr`, `set_mem_offset`, `clear_mem_offset`, `set_mem_size`, `clear_mem_size`, `change_address`, `adjust_address_1`, `adjust_automodify_address_1`, `offset_address`, `replace_equiv_address`, `replace_equiv_address_nv`, `force_reload_address`, `widen_memory_access`, `get_spill_slot_decl`, and `set_mem_attrs_for_spill`.
- Instruction-copying and initialization helpers include `copy_insn_1`, `copy_insn`, `copy_delay_slot_insn`, `emit_copy_of_insn_after`, `init_emit`, `init_emit_regs`, `init_derived_machine_modes`, and `init_emit_once`.
- Location and barrier helpers include `insn_locations_init`, `insn_locations_finalize`, `set_curr_insn_location`, `curr_insn_location`, `set_insn_locations`, `insn_scope`, `insn_line`, `insn_file`, `insn_location`, `need_atomic_barrier_p`, and `gen_int_shift_amount`.
- `address_reload_context::emit_autoinc` encapsulates a reload strategy for autoincrement/autodecrement addresses and is designed for override in derived contexts.

## Control flow
- One-time startup flows through `init_emit_once`, which creates constant/hash tables, populates canonical small constants, initializes vector constants across mode classes, and builds canonical `PC`, `RETURN`, and `SIMPLE_RETURN` nodes.
- Per-target startup continues with `init_emit_regs` and `init_derived_machine_modes`, which allocate hard/virtual register RTL, initialize default `mode_mem_attrs`, and derive `byte_mode`, `word_mode`, and `ptr_mode`.
- Per-function startup uses `init_emit` to reset the current insn sequence, restart UID allocation, allocate pseudo-register metadata arrays, copy hard-register RTL into the current function table, and mark virtual stack-related registers as pointers.
- Memory attribute propagation is centered on `set_mem_attributes_minus_bitpos`: it inspects the incoming tree or type, derives alias set, volatility, pointer-ness, read-only/notrap flags, address space, base object, alignment, offset, and size, then writes the normalized result via `set_mem_attrs`.
- Address rewriting funnels through `change_address_1` and `adjust_address_1`: addresses may be validated, offset folded into special forms like `LO_SUM` or `ZERO_EXTEND`, object/alias metadata may be preserved or dropped depending on what is provably still in-bounds, and the result is materialized as either the original `MEM`, a copied `MEM`, or a new `MEM`.
- Reload-related control flow in `force_reload_address` branches on autoincrement RTX codes. Plain addresses become `force_reg` temporaries; autoincrement forms route through `address_reload_context::emit_autoinc`, which tries direct recognized increments first and falls back to explicit copy/add/store sequences if recognition fails.
- `copy_insn_1` recursively duplicates instruction patterns while intentionally preserving sharable nodes like hard-register clobbers and canonical constants, special-casing `SCRATCH` and `ASM_OPERANDS` so duplicated patterns remain valid for recognition and later mutation.

## Dependencies
- The file depends directly on a wide cross-section of GCC middle-end headers, notably `rtl.h`, `backend.h`, `target.h`, `tree.h`, `df.h`, `regs.h`, `recog.h`, `alias.h`, `varasm.h`, `cfgrtl.h`, `explow.h`, `expr.h`, `optabs.h`, `gimple.h`, and `gimple-ssa.h`.
- It relies on target hooks and target macros such as `targetm`, `Pmode`, `STACK_POINTER_REGNUM`, `STRICT_ALIGNMENT`, `POINTERS_EXTEND_UNSIGNED`, and `TARGET_SUPPORTS_WIDE_INT`.
- Hash-consing and GC behavior depend on GCC garbage-collected allocators and `hash_table<...>::create_ggc`.
- Several helpers delegate to other subsystems without reimplementing them here, including alias analysis (`get_alias_set`, `alias_sets_conflict_p`), address validation (`memory_address_addr_space_p`, `memory_address_addr_space`), simplification (`simplify_gen_binary`, `simplify_binary_operation`), tree analysis (`get_base_address`, `get_object_alignment_1`, `tree_could_trap_p`), and instruction emission/recognition (`emit_insn`, `gen_move_insn`, `recog_memoized`).

## Integration points
- Machine-generated instruction emitters in `insn-emit.cc` build raw patterns, while this file provides the stable helper layer for constructing and manipulating the `rtx` objects those patterns use.
- Front-end and gimplification code feed tree/type information into `set_mem_attributes` and declaration-registration helpers so later RTL passes can preserve alias, size, and debug provenance.
- Register allocation, reload, and LRA consume the register and `MEM` metadata this file attaches; the comments and assertions around hard registers, spill slots, and address validation show those contracts are deliberate.
- CFG and scheduling passes depend on `emit_copy_of_insn_after`, `copy_delay_slot_insn`, label-use maintenance, and location propagation when cloning or moving instructions.
- Atomic lowering and target memory-model handling query `need_atomic_barrier_p` for pre/post barrier policy.

## Risks
- This file owns high-value invariants. Incorrect `MEM_ATTRS`, alias sets, or alignment updates can silently miscompile by enabling invalid aliasing, overly aggressive motion, or illegal memory accesses.
- `change_address_1` and `adjust_address_1` deliberately preserve or drop object identity depending on proof strength. Small mistakes here can either pessimize heavily or retain stale provenance that should have been invalidated.
- `copy_insn_1` mixes sharing and duplication rules; mistakes around `SCRATCH`, `ASM_OPERANDS`, or pseudo clobbers would surface as recognizer instability or unsafe register renaming.
- The file is highly target-sensitive. Branches on `TARGET_SUPPORTS_WIDE_INT`, `STRICT_ALIGNMENT`, `POINTERS_EXTEND_UNSIGNED`, reload state, and address spaces mean behavior can vary materially across ports.
- Startup ordering matters: helpers such as constant builders and register initializers assume one-time tables and canonical RTL objects were already created.

## Test/build signals
- There are no local selftests in this file, so confidence comes mainly from the fact that this code underpins general RTL expansion and would be exercised by almost every GCC build and test run.
- The file includes `selftest` only indirectly through other subsystems, not through in-file tests.
- Build health signals should include successful compilation across multiple targets, because much of the logic is gated by target hooks and mode families rather than a single generic path.
