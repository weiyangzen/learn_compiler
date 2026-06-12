# Chunk Research: chunk_097388b23ff7_0002

Source path: `sources/gcc/gcc/config/sparc/sparc.cc`
Line range: 9059-13991

## Overview

This chunk covers a large late section of GCC's SPARC target implementation. It starts at the closing tail of a preceding move-splitting helper, then defines move splitting for wide register/memory moves, `ldd`/`std` peephole validation, assembler operand/address printing, integer object assembly, `.proc` type codes, nested-function trampoline emission, scheduler cost hooks, deferred switch table output, 64-bit high-bit tracking, profiling, Solaris section output, sibling-call eligibility, libfunc naming, SPARC FPU/VIS builtin registration/expansion/folding, RTL costs, register move/reload hooks, thunk output, file-end GOT helper emission, memory barriers and atomics, vector permutation/init expansion, conditional moves, register-mode policy, floating-point environment expansion, and final target hooks through `#include "gt-sparc.h"`.

The code is mostly target-hook and expander infrastructure. It mutates GCC RTL streams, target global flags/state, builtin tables, section/file output, and several SPARC-specific globals such as deferred case-vector lists and leaf/PIC/GOT state.

## APIs

- Move and peephole helpers: `sparc_split_mem_reg`, `sparc_split_reg_reg_legitimate`, `sparc_split_reg_reg`, `registers_ok_for_ldd_peep`, `mems_ok_for_ldd_peep`, `widen_mem_for_ldd_peep`, `register_ok_for_ldd`, and `memory_ok_for_ldd` validate/split wide moves and identify legal paired load/store opportunities.
- Assembler output hooks: `sparc_print_operand_punct_valid_p`, `sparc_print_operand`, `sparc_print_operand_address`, `sparc_assemble_integer`, `sparc_type_code`, Solaris `sparc_solaris_elf_asm_named_section`, `sparc_output_dwarf_dtprel`, `sparc_output_cfi_directive`, `sparc_dw_cfi_oprnd1_desc`, `sparc_file_end`, and optional `sparc_mangle_type`.
- Trampoline/profiling/thunk codegen: `sparc32_initialize_trampoline`, `sparc64_initialize_trampoline`, `sparc_trampoline_init`, `sparc_profile_hook`, `emit_and_preserve`, `sparc_output_mi_thunk`, and `sparc_can_output_mi_thunk`.
- Scheduling and cost hooks: `supersparc_adjust_cost`, `hypersparc_adjust_cost`, `leon5_adjust_cost`, `sparc_adjust_cost`, `sparc_sched_init`, `sparc_use_sched_lookahead`, `sparc_issue_rate`, `sparc_branch_cost`, `sparc_rtx_costs`, and `sparc_register_move_cost`.
- Case-vector and 64-bit helpers: `sparc_defer_case_vector`, `sparc_output_addr_vec`, `sparc_output_addr_diff_vec`, `sparc_output_deferred_case_vectors`, `set_extends`, `sparc_check_64`, `output_v8plus_shift`, and `output_v8plus_mult`.
- ABI/runtime setup: `sparc_function_ok_for_sibcall`, `sparc_init_libfuncs`, `sparc_init_machine_status`, `sparc_asan_shadow_offset`, `sparc_frame_pointer_required`, `sparc_can_eliminate`, `sparc_conditional_register_usage`, `sparc_use_pseudo_pic_reg`, and `sparc_init_pic_reg`.
- Builtin support: the `sparc_builtins` enum, `sparc_builtins[]`, `sparc_builtins_icode[]`, `check_constant_argument`, `def_builtin`, `def_builtin_const`, `sparc_init_builtins`, `sparc_fpu_init_builtins`, `sparc_vis_init_builtins`, `sparc_builtin_decl`, `sparc_expand_builtin`, `sparc_vis_mul8x16`, `sparc_handle_vis_mul8x16`, and `sparc_fold_builtin`.
- Atomics and vector expansion: `sparc_emit_membar_for_model`, `sparc_expand_compare_and_swap_12`, `sparc_expand_compare_and_swap`, `sparc_expand_vec_perm_bmask`, `sparc_vectorize_vec_perm_const`, `sparc_get_mask_mode`, `vector_init_bshuffle`, `vector_init_fpmerge`, `vector_init_faligndata`, `sparc_expand_vector_init`, `sparc_expand_conditional_move`, and `sparc_expand_vcond_mask`.
- Register/reload/mode hooks: `sparc_preferred_reload_class`, `sparc_secondary_reload`, `sparc_secondary_memory_needed`, `sparc_secondary_memory_needed_mode`, `sparc_regmode_natural_size`, `sparc_hard_regno_nregs`, `sparc_hard_regno_mode_ok`, `sparc_modes_tieable_p`, `sparc_cstore_mode`, `sparc_atomic_assign_expand_fenv`, `sparc_can_change_mode_class`, `sparc_constant_alignment`, `sparc_zero_call_used_regs`, and `sparc_c_mode_for_floating_type`.

## Control Flow

Move splitting is local and RTL-emitting. `sparc_split_mem_reg` splits a wide store into high/low `MODE` stores. `sparc_split_reg_reg_legitimate` accepts hard register pairs after reload, with extra VIS3 integer/FP register transfers. `sparc_split_reg_reg` emits high/low moves and reverses order when destination high overlaps source low. The `ldd`/`std` peephole helpers require even hard registers, non-volatile aligned memory, same base register, consecutive offsets, and no first-load address dependency on the first destination register.

Operand printing is a switch on print modifier code. Punctuation modifiers implement delay-slot/no-op and SPARC ABI return-address details; letter modifiers print restore-adjusted registers, register-pair names, condition registers, addresses, logical opcode names, condition mnemonics, sign-extended immediates, and FSR/memory operands. The default path prints registers, bracketed memory, `%hi`, `lo_sum`, or target constants. Address printing handles register, register-plus-offset, register-plus-index/symbol, `LO_SUM`, PIC label differences, and absolute constants.

Trampoline initialization emits either four 32-bit instructions plus cache flushes for 32-bit SPARC or a 64-bit trampoline with PC-relative loads of embedded context/function pointers. `sparc_trampoline_init` forces function/static-chain addresses into `Pmode` registers and dispatches by `TARGET_ARCH64`.

Scheduler hooks adjust dependency costs by CPU. SuperSPARC adds penalties for load/store-address/shift dependencies and suppresses some integer anti/output costs. HyperSPARC/Sparclite86x handle store-address, store-load address equality, compare-to-branch, and FP compare branch latency. LEON5 penalizes ALU-to-store-data and FPU anti-dependencies. The generic hook dispatches on `sparc_cpu`; lookahead and issue rate also switch on processor family.

Deferred case-vector output appends vectors to either absolute or difference lists, then `sparc_output_deferred_case_vectors` switches back to the current function section, aligns to function boundary, emits all queued vectors, and clears both global lists. `sparc_check_64` walks backward from an instruction, or from the last insn when a register has a single DF def, using `set_extends` to decide whether a register's high bits are zero, sign-extended, or unknown.

Builtin initialization first registers FPU builtins when `TARGET_FPU`, then VIS builtins when `TARGET_VIS`. VIS setup builds many vector/scalar function types and conditionally registers families for VIS1, VIS2, VIS3, VIS3B, VIS4, and VIS4B. `sparc_expand_builtin` derives the MD builtin code, allocates/validates a result register, expands arguments, enforces immediate-argument predicates for dictionary-unpack and shifted-compare builtins, rewrites FSR pointer arguments to `MEM`, adapts scalar modes to singleton vector modes, emits the selected `GEN_FCN`, and returns the result or `const0_rtx`. `sparc_fold_builtin` constant-folds ignored pure builtins, `fexpand`, selected 8x16 multiply builtins, `fpmerge`, and `pdist`/`pdistn`.

Thunk output builds a minimal RTL function body. It selects incoming/outgoing argument registers based on flat mode and delayed-branch availability, adjusts the `this` pointer by `delta` and optional negative virtual-call offset, emits either a normal sibling call or manual jump sequence, runs branch shortening and final assembly output, then restores `reload_completed` and `epilogue_completed`.

Atomic compare-and-swap expansion emits pre/post membars according to the requested memory model. QI/HI CAS is synthesized with a 32-bit CAS loop over the containing aligned word, using endian-sensitive byte/halfword bit positions, masks, retry-on-interference logic, and result extraction. SI/DI CAS directly emits the machine pattern and computes the boolean result with `emit_store_flag`.

Vector permutation uses VIS2 `bmask`/`bshuffle`: constant V8QI permutations build a nibble mask from `vec_perm_indices`, while non-byte modes rely on generic lowering to V8QI. Vector initialization prefers constant vectors, direct scalar moves for single-element or word-pair cases, VIS2 bshuffle for splats, VIS fpmerge/faligndata fallbacks for all-same V8QI/V4HI, and stack temporaries for general mixed values.

## State

- Global SPARC codegen state read or mutated here includes `sparc_cpu`, `sparc_costs`, `sparc_memory_model`, `sparc_code_model`, `sparc_leaf_function_p`, `sparc_indent_opcode`, `sparc_std_struct_return`, `got_helper_needed`, `got_helper_rtx`, `got_register_rtx`, `pic_offset_table_rtx`, `reload_completed`, and `epilogue_completed`.
- Deferred switch data is stored in GC roots `sparc_addr_diff_list` and `sparc_addr_list` until `sparc_output_deferred_case_vectors` emits and clears them.
- Builtin state is held in GC root `sparc_builtins[SPARC_BUILTIN_MAX]` and parallel `sparc_builtins_icode[]`; enum ordering encodes contiguous groups for dictionary-unpack and shifted-compare constant checks.
- Register allocation policy mutates `fixed_regs`, `global_regs`, `sparc_leaf_regs`, and `crtl->uses_only_leaf_regs`; it honors user-fixed application registers and reserves `%g4`, `%g5`, PIC, FPU, V9 FP/FCC, and GSR registers depending on target flags.
- RTL expansion functions mutate the current instruction stream through `emit_insn`, `emit_move_insn`, `emit_call_insn`, `emit_jump_insn`, labels, barriers, temporary stack slots, and inserted entry-edge PIC initialization.
- File/assembler state is written through `asm_out_file`, section switching, labels, CFI directives, deferred GOT helper output, Solaris file-end hooks, and executable-stack indication.
- Floating environment expansion builds temporary `tree` variables for FSR save/restore and composes `hold`, `clear`, and `update` expressions used by atomic floating-point assignment lowering.

## Dependencies

- GCC RTL/tree infrastructure: `rtx`, `rtx_insn`, `tree`, `machine_mode`, `insn_code`, `reg_class_t`, `HARD_REG_SET`, `dw_cfi_ref`, `emit_*`, `gen_rtx_*`, `GEN_FCN`, `insn_data`, `PATTERN`, `SET_SRC`, `SET_DEST`, `df`, `DF_REG_DEF_COUNT`, and many mode/code predicates.
- SPARC target macros and generated patterns: register predicates/classes (`SPARC_INT_REG_P`, `SPARC_FP_REG_P`, `FP_REG_CLASS_P`), register numbers, ABI constants, stack bias/alignment, code model flags, VIS feature flags, memory model flags, and generated `gen_*` patterns such as CAS, membar, VIS bmask/bshuffle/faligndata, sibcall, flush, and v8plus arithmetic.
- Assembler/output dependencies: `output_addr_const`, `output_address`, `assemble_integer_with_op`, `assemble_aligned_integer`, `default_assemble_integer`, `ASM_OUTPUT_*` case-vector/label/align macros, Solaris section helpers, DWARF CFI helpers, and section-selection APIs.
- Builtin dependencies: `add_builtin_function`, `build_function_type_list`, vector type builders, builtin decl lookup, SPARC machine-description `CODE_FOR_*` values for all FPU/VIS intrinsics, and frontend folding/tree builders.
- Cost and scheduling dependencies: machine-description attributes (`get_attr_type`, `TYPE_*`), `recog_memoized`, `fpop_insn_p`, `sparc_costs` fields, and generic `rtx_cost`.
- Runtime/libfunc dependencies: `MCOUNT_FUNCTION`, `NO_PROFILE_COUNTERS`, Sun/SPARC ABI libfunc names (`.umul`, `.div`, `_Q_*`, `__mul64`, conversion helpers), optional `__enable_execute_stack`, and optional GOT helper emission.
- Cross-file target hook wiring is outside this chunk: these static functions are referenced by the SPARC `targetm` hook initializer and by generated GCC backend code elsewhere in `sparc.cc`/headers.

## Risks

- Boundary risk: line 9059 begins with closing braces from a previous helper, so this chunk alone does not identify the preceding function or the branch state that reaches this boundary.
- Operand printing is modifier-sensitive and ABI-sensitive. Small changes to `%#`, `%*`, `%(`, `%)`, `%Y`, condition-code modes, `LO_SUM`, or PIC difference formatting can silently emit invalid or ABI-incompatible assembly.
- `sparc_print_operand` assumes many operands have the expected RTL shape and may call `output_operand_lossage` or `gcc_unreachable`; MD pattern constraints must stay synchronized with these cases.
- Peephole `ldd`/`std` validation relies on exact register parity, memory alignment, non-volatility, and base-plus-constant forms. Missing an address dependency can miscompile paired loads where the first loaded register is also the base.
- `sparc_check_64` is a heuristic backward scan. It deliberately gives up at unknown control flow unless a single-def condition is known; overtrusting it would corrupt V8+ wide multiply/shift output.
- Trampoline code embeds raw instruction opcodes and CPU-specific cache flush assumptions. Opcode, alignment, or flush changes affect nested functions and executable-stack behavior.
- Builtin enum order is a correctness contract. The dictionary-unpack and shifted-compare enum ranges must remain contiguous for constant-argument validation, and every registered `CODE_FOR_*` pattern must match the declared function type and operand predicates.
- VIS builtin registration has many target-feature splits by `TARGET_ARCH64`, `TARGET_VIS*`, and vector lane type. A wrong type descriptor can expose a builtin with the wrong ABI or create invalid RTL during expansion.
- QI/HI compare-and-swap synthesis depends on big-endian byte/halfword position transforms, volatile propagation, alias barrier memory, and retry-loop correctness. Edits here can break atomicity or return the wrong old value.
- `sparc_output_mi_thunk` temporarily forces global compiler state (`reload_completed`, `epilogue_completed`, leaf flags) and manually emits/finalizes RTL. Early exits or state leaks would affect later code generation.
- Register usage hooks mutate global allocation arrays based on target flags and user `-ffixed` settings; mistakes can reserve allocatable registers or allocate architecturally unavailable FP/FCC registers.
- File-end GOT helper emission conditionally creates a linkonce hidden function or raw label and emits CFI only under DWARF support. It depends on previous chunks setting `got_helper_needed` and `got_helper_rtx` correctly.

## Unresolved Cross-Chunk References

- The function ending at the first visible lines precedes line 9059; its name, purpose, and state are outside this chunk.
- Target hook registration that connects many static functions in this chunk to GCC's `targetm` is outside the visible range.
- Definitions of SPARC register classes, target flags, ABI constants, processor enum values, code-model constants, memory-model enum values, and `sparc_costs` layout are in surrounding headers or earlier chunks.
- Generated instruction patterns and `CODE_FOR_*` values used by trampoline flushes, VIS builtins, CAS, membar, v8plus shifts/multiplies, conditional moves, and vector operations come from SPARC machine-description files, not this chunk.
- Helper implementations referenced here but not defined in the range include PIC/GOT address loading, symbolic constant emission, floating-library compare emission, target address predicates, `mem_min_alignment`, `only_leaf_regs_used`, `load_got_register`, `sparc_legitimize_pic_address`, `sparc_emit_set_symbolic_const64`, and Solaris support routines.
- Later use of the final target-hook functions is generated through `gt-sparc.h` and GCC hook tables outside this chunk; this range ends immediately after the last local hook definitions.
