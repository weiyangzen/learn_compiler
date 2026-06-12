# Research: sources/gcc/gcc/config/mips/mips.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4de40d32e23e_0001: lines 1-8473
- chunk_d7303f70cd36_0002: lines 8474-16530
- chunk_c1dbd3cd2614_0003: lines 16531-23696

## Synthesized Findings

### chunk_4de40d32e23e_0001 lines 1-8473

# Chunk Research: chunk_4de40d32e23e_0001

Source path: `sources/gcc/gcc/config/mips/mips.cc`  
Line range: 1-8473

## Scope

This chunk covers the first 8473 lines of the GCC MIPS backend implementation. It includes the file prologue and target includes, core MIPS address and symbol classification, target global state, CPU cost data, function and type attribute handling, integer constant synthesis, address legitimation, TLS expansion, move expansion and output, RTL cost hooks, comparison and conditional operation expansion, ABI argument and return-value handling, varargs support, MIPS16 support stubs, call expansion, sibcall checks, and the first by-pieces policy hooks.

The chunk ends immediately after `mips_store_by_pieces_p()` and the opening comment for the next straight-line memory move routine. Bulk move emission, prologue/epilogue handling, option initialization, final target hook registration, builtins, asm output helpers, scheduling hooks, and late reorg logic continue outside this range.

## APIs And Entry Points

- Address, symbol, and constant legality:
  - `mips_legitimate_constant_p()`
  - `mips_symbolic_constant_p()`
  - `mips_regno_mode_ok_for_base_p()`
  - `mips_legitimate_address_p()`
  - `mips_stack_address_p()`
  - `mips_address_insns()`
  - `mips_const_insns()`
  - `mips_split_const_insns()`
  - `mips_cannot_force_const_mem()`
  - `mips_use_blocks_for_constant_p()`
- Symbol and relocation construction:
  - `mips_unspec_address()`
  - `mips_strip_unspec_address()`
  - `mips_got_load()`
  - `mips_split_symbol()`
  - `mips_pic_base_register()`
- TLS and special MIPS16 helper expansion:
  - `mips_expand_thread_pointer()`
  - `mips16_expand_get_fcsr()`
  - `mips16_expand_set_fcsr()`
- RTL move and arithmetic expansion:
  - `mips_emit_move()`
  - `mips_emit_binary()`
  - `mips_move_integer()`
  - `mips_legitimize_move()`
  - `mips_rewrite_small_data()`
  - `mips_split_move_p()`
  - `mips_split_move()`
  - `mips_split_move_insn_p()`
  - `mips_split_move_insn()`
  - MSA split helpers: `mips_split_128bit_move_p()`, `mips_split_128bit_move()`, `mips_split_msa_copy_d()`, `mips_split_msa_insert_d()`, `mips_split_msa_fill_d()`
- Output and cost hooks:
  - `mips_insn_cost()`
  - `mips_rtx_costs()`
  - `mips_address_cost()`
  - `mips_output_move()`
  - `mips_output_compare()`
  - `mips_no_speculation_in_delay_slots_p()`
- Compare, branch, conditional, and trap expanders:
  - `mips_expand_scc()`
  - `mips_expand_conditional_branch()`
  - `mips_expand_vcondv2sf()`
  - `mips_expand_conditional_move()`
  - `mips_expand_conditional_trap()`
- ABI and call hooks:
  - `mips_init_cumulative_args()`
  - `mips_function_arg()`
  - `mips_function_arg_advance()`
  - `mips_arg_partial_bytes()`
  - `mips_function_arg_boundary()`
  - `mips_get_reg_raw_mode()`
  - `mips_function_arg_padding()`
  - `mips_pad_reg_upward()`
  - `mips_pass_by_reference()`
  - `mips_callee_copies()`
  - `mips_function_value()`
  - `mips_libcall_value()`
  - `mips_function_value_regno_p()`
  - `mips_return_in_memory()`
  - `mips_setup_incoming_varargs()`
  - `mips_build_builtin_va_list()`
  - `mips_va_start()`
  - `mips_gimplify_va_arg_expr()`
  - `mips_expand_call()`
  - `mips_split_call()`
  - `mips_function_ok_for_sibcall()`
- By-pieces policy hooks in this chunk:
  - `mips_use_by_pieces_infrastructure_p()`
  - `mips_store_by_pieces_p()`

## Major Data Structures And State

The chunk defines several local structures that organize backend decisions:

- `mips_address_info` classifies RTL addresses as base-register, `LO_SUM`, small integer, or symbolic addresses and records the base register, offset, and `mips_symbol_type`.
- `mips_arg_info` records one ABI argument's FPR eligibility, register words and offset, stack words, and stack offset.
- `mips_integer_op` represents one operation in a synthesized integer constant sequence.
- `mips16e_save_restore_info` describes compressed SAVE/RESTORE register masks and stack size.
- `mips_rtx_cost_data` stores processor-specific costs for FP add/multiply/divide, integer multiply/divide, branches, and memory latency.
- `mips_multi_member` records one label or instruction in a buffered multi-instruction asm sequence.
- `mips16_stub` tracks generated MIPS16 hard-float call stubs by function name and whether they handle FPR returns.
- `mips_one_only_stub` is an abstract base for one-definition support stubs emitted once per translation unit.

Important global state introduced or used here includes:

- Target selection and tuning: `mips_arch`, `mips_arch_info`, `mips_tune`, `mips_tune_info`, `mips_isa`, `mips_isa_rev`, `mips_isa_option_info`, `mips_cost`, `mips_tuning_info`.
- Base option state: `mips_base_target_flags`, `mips_base_compression_flags`, `mips_base_code_readable`, and saved scheduler/alignment flags.
- Register and debug tables: `mips_dwarf_regno`, `mips_regno_to_class`, `mips_hard_regno_mode_ok_p`.
- Relocation policy arrays: `mips_split_p`, `mips_split_hi_p`, `mips_use_pcrel_pool_p`, `mips_lo_relocs`, `mips_hi_relocs`.
- Per-function or emitted-object helpers: `mips_epilogue`, `mips16_globals`, `micromips_globals`, `mips_tls_symbol`, `mips16_rdhwr_stub`, `mips16_get_fcsr_stub`, `mips16_set_fcsr_stub`, `mips16_local_aliases`, `mips16_stubs`.
- Attribute support state: `mflip_mips16_htab`, `mips16_flipper`, and `mips_attribute_table`.
- Small data and output state: `mips_small_data_threshold`, `num_source_filenames`, `current_function_file`, `mips_output_filename_first_time`, and the asm switch trackers `mips_noreorder`, `mips_nomacro`, `mips_noat`.

## Control Flow

### Initialization Tables And Attributes

The file begins by declaring MIPS-specific macros for UNSPEC symbolic addresses, delayed-branch sequence traversal, opcode construction, and stack-step limits. It defines enum and table data for builtin function types, builtin lowering kinds, floating-point condition names, CPU descriptions, and processor cost records.

The attribute table recognizes call-distance attributes, compression-mode attributes (`mips16`, `nomips16`, `micromips`, `nomicromips`, `nocompression`), `code_readable`, and interrupt-related attributes. Attribute handling then:

- validates `code_readable`, `interrupt`, and `use_shadow_register_set` arguments;
- derives function compression mode from attributes and ambient target flags;
- injects alternating `mips16`/`nomips16` choices under `-mflip-mips16`;
- rejects conflicting compression attributes;
- blocks inlining between functions compiled for different compressed ISA modes.

Interrupt metadata helpers decode interrupt masks, shadow register set use, masked-interrupt behavior, and debug exception returns for later prologue and epilogue code outside this chunk.

### Constants, Symbols, And Addresses

Integer constants are synthesized by `mips_build_integer()` using recursive high/lower/shift decomposition into `LUI`, `IOR`, `PLUS`, and `ASHIFT` style operations. `mips_const_insns()` uses this and the symbol classifiers to estimate whether a constant is directly loadable, needs high/low splitting, can be loaded from a pool, or is invalid for immediate use.

Symbol classification is centralized in `mips_classify_symbol()` and `mips_symbolic_constant_p()`. These functions combine target mode, ABI PIC mode, local/global binding, TLS model, constant-pool placement, small-data flags, MIPS16 PC-relative text loads, and relocation offset restrictions into a `mips_symbol_type`. Later routines use the type to decide whether addresses need GOT loads, GP-relative `LO_SUM`, absolute high/low sequences, PC-relative loads, or TLS-specific sequences.

Address legality flows through:

1. `mips_classify_address()` recognizes register-plus-offset, `LO_SUM`, small integer, and symbolic address forms.
2. `mips_valid_base_register_p()`, `mips_valid_offset_p()`, and `mips_valid_lo_sum_p()` enforce base-register class, MIPS16 base restrictions, MSA offset scaling, multiword offset safety, and relocation availability.
3. `mips_legitimize_address()` handles TLS symbols, symbolic high/low splitting, and out-of-range base-plus-offset expressions.
4. Cost helpers count address and load/store instruction needs, taking MIPS16 instruction length inflation, multiword splitting, MSA LD/ST restrictions, and symbolic relocation sequences into account.

### GOT, GP, TLS, And Small Data

`mips_pic_base_register()` returns either the real `$gp`, a MIPS16 pseudo copy of `$gp`, or a temporary initialized by a load-GP sequence. `mips_got_load()` builds GOT accesses around that base and wraps call GOT loads in `UNSPEC_LOAD_CALL` so call lowering can model lazy binding and GOT version dependencies.

TLS lowering in `mips_legitimize_tls_address()` handles:

- global dynamic and local dynamic via `__tls_get_addr` calls emitted by `mips_call_tls_get_addr()`;
- initial exec by loading a GOTTPREL offset and adding the thread pointer;
- local exec by adding a TPREL offset to the thread pointer.

MIPS16 cannot directly use some instructions, so thread-pointer and FCSR get/set operations can be routed through one-only support stubs (`__mips16_rdhwr`, `__mips16_get_fcsr`, `__mips16_set_fcsr`).

Small-data rewriting detects GP-relative symbolic references that appear directly in RTL and rewrites them into explicit `LO_SUM(pic_offset_table_rtx, symbol)` forms, while deliberately skipping nested `LO_SUM` and `ASM_OPERANDS`.

### Costing

`mips_rtx_costs()` is the main expression cost model in this range. It includes special cases for:

- cheap compare constants under optab probing;
- MIPS16 immediate encodings;
- direct constant synthesis versus constant-pool loads;
- memory addresses and indexed MSA/LX/LWXS forms;
- doubleword arithmetic expansion;
- clear-upper32 AND as zero-extension;
- CINS, LSA/DLSA, rotate, shift, FMA, reciprocal, divide, multiply, highpart multiply, and sign/zero extension cases;
- conditional move patterns recognized through a temporary raw insn.

`mips_insn_cost()` prefers recognized instruction attributes (`insn_count` and `perf_ratio`) when optimizing for speed, falling back to `pattern_cost()`. `mips_address_cost()` delegates to address instruction counts. The cost model depends heavily on `mips_cost`, which is selected from the processor cost table outside this chunk.

### Move Expansion And Assembly Output

Move expansion has three layers:

- `mips_legitimize_move()` fixes invalid move shapes, including memory-to-memory moves, constants that are immediate operands but not move operands, TLS symbols, high/low symbolic constants, and constant-pool references with explicit relocations.
- `mips_split_move_p()` and `mips_split_move()` split multiword, MD/HI/LO, FPR, and MSA moves when required. They handle subword ordering, register overlap hazards, and a local forwarding optimization to the immediately following store-like instruction.
- `mips_output_move()` maps legal final move patterns to assembly strings for GPRs, FPRs, MSA vector registers, coprocessor registers, memory, zero, constants, high parts, symbolic loads, GP moves, and DSP accumulators.

The MSA helpers split 128-bit scalar/vector transfers between GPR words and MSA registers, and lower doubleword copy/insert/fill operations through word-level MSA instructions when needed.

### Comparisons And Conditional Operations

Integer comparisons are canonicalized around the forms that MIPS can encode directly. `mips_emit_int_order_test()` tries the requested comparison, then its inverse, then forces the second operand into a register. Equality comparisons use XOR or subtraction through `mips_zero_if_equal()`.

Floating-point comparisons allocate condition-code registers with `mips_allocate_fcc()` using a round-robin scheme over hardware FCC registers. `mips_reversed_fp_cond()` handles conditions that must be represented by reversed FP conditions and false tests on pre-CCF ISAs.

`mips_emit_compare()` normalizes comparisons for branches and conditional moves. It handles integer EQ/NE and order tests, compact-branch-capable targets, fixed-point DSP condition codes, and FP compare generation. The public expanders then build SCC results, conditional branches, V2SF vector conditionals, conditional moves, and conditional traps.

### ABI Argument, Return, And Varargs Handling

`mips_get_arg_info()` is the central ABI argument classifier. It computes size, word count, FPR eligibility, doubleword alignment, register offset, stack offset, register words, and stack words under EABI, o32/o64, and n32/n64 rules. Later hooks use this to return argument locations, advance cumulative state, report partial-register arguments, and select stack/register padding.

Special ABI handling in this chunk includes:

- n32/n64 record arguments whose 64-bit chunks contain aligned double fields and therefore use FPRs for those chunks;
- complex floating-point arguments in FPR pairs;
- old-ABI `fp_code` construction for MIPS16 hard-float stubs;
- C++ zero-width field and C++17 empty-base psABI diagnostics for argument passing and returns;
- return values in FPRs for scalar, complex, vector, and selected record types;
- big-endian NewABI aggregate returns in the most significant register bytes;
- EABI pass-by-reference and callee-copy rules.

Varargs support has two paths:

- Standard pointer-style `va_list` uses `mips_std_gimplify_va_arg_expr()`, which aligns even zero-sized types and adjusts dereference type alignment to match actual stack alignment.
- EABI floating varargs builds a record `va_list` with overflow pointer, GPR/FPR save-area tops, GPR/FPR offsets, and padding. `mips_setup_incoming_varargs()` saves remaining argument registers, `mips_va_start()` initializes the fields, and `mips_gimplify_va_arg_expr()` selects between register save areas and overflow stack slots.

### MIPS16 Stubs And Calls

This chunk contains both one-only support stubs and hard-float MIPS16 ABI stubs. Stub generation uses helper routines to start unique functions, emit `.set mips16`/`.set nomips16` and micromips state, emit patchable function entries, output `.ent`/`.end`, and finish one-only stub objects.

MIPS16 hard-float support includes:

- local aliases for locally-defined MIPS16 functions;
- function-entry stubs that move normal-mode FPR arguments into soft-float GPR positions before jumping to MIPS16 code;
- call stubs that move GPR arguments into FPRs, call normal-mode functions, and optionally move FPR return values back to GPRs;
- libgcc call-stub selection for indirect calls;
- special return-value copying through `__mips16_ret_*` helpers.

`mips_expand_call()` first gives MIPS16 hard-float stub logic a chance to handle or redirect the call, then legitimizes non-callable addresses, selects call or call-value patterns, handles multiple FPR return registers represented as `PARALLEL`, and delegates final call emission to `mips_emit_call_insn()`. Final call emission models `$25`, `$gp`, GOT version register use, lazy binding, MIPS16 PIC temporary clobbers, and post-call GOT updates.

Sibling-call acceptance rejects disabled sibcalls, interrupt handlers, direct calls that may need JALX between compressed and uncompressed modes, and cases where a lazy-binding stub would need a call-saved `$gp`.

### By-Pieces Policy

The chunk ends with `mips_use_by_pieces_infrastructure_p()` and `mips_store_by_pieces_p()`. These decide when tree or RTL by-pieces expansion should be used instead of `cpymemsi` or block-copy sequences, based on operation kind, current expansion phase, size, and alignment. The actual straight-line move emission begins after the assigned line range.

## Dependencies

This code is tightly coupled to GCC RTL, tree, and target-hook infrastructure through headers included at the top of the file. It uses:

- target macros, predicates, modes, register numbers, ABI constants, and symbol types from MIPS headers such as `mips.h`, `mips-protos.h`, generated `insn-*` headers, and included `.def` files;
- generated instruction constructors and predicates such as `gen_call_internal`, `gen_tls_get_tp`, `gen_unspec_got`, `move_operand`, `call_insn_operand`, and many MSA/FPR move patterns;
- GCC tree and gimple APIs for attributes, declarations, types, `va_list`, psABI diagnostics, and built-in lowering;
- RTL APIs for `rtx`, `emit_insn`, `emit_call_insn`, `force_reg`, `LO_SUM`, `HIGH`, `UNSPEC`, notes, function usage, and cost queries;
- assembler output hooks and globals such as `asm_out_file`, `assemble_start_function`, `ASM_OUTPUT_FUNCTION_LABEL`, section selection, and symbol naming;
- target hooks implemented elsewhere, including binding locality, constant memory policy, by-pieces defaults, and call/section hooks.

Several functions in this chunk call routines defined later in `mips.cc`, including but not limited to `mips_current_loadgp_style()`, `mips_restore_gp_from_cprestore_slot()`, and `mips_output_jump()`. They also rely on later initialization of global policy arrays such as `mips_split_p`, `mips_lo_relocs`, and `mips_hi_relocs`.

## Risks And Edge Cases

- Symbol classification is sensitive to ABI, PIC level, local/global binding, weak symbols, TLS models, small-data settings, and explicit relocations. A mismatch can create invalid relocations, GOT overflows, or incorrectly pool data that must remain inline.
- MIPS16 and microMIPS mode decisions affect inlining, direct branch/call legality, JALX needs, GP availability, and stub generation. Conflicting or missing attributes can silently change code generation mode unless caught by the attribute checks.
- TLS lowering assumes that non-ABICALLS code can reduce all TLS models to local exec. Changes to TLS model selection or static/dynamic assumptions must preserve this invariant.
- Address cost and legality for MSA loads/stores use scaled immediate constraints and reject many otherwise normal MIPS addresses. Missing those checks can lead to unrecognizable or assembler-invalid vector memory patterns.
- Multiword and 128-bit move splitting must preserve subword order across endianness, FPR pair ordering, MD/HI/LO registers, and overlapping source/destination registers. The local forwarding optimization after split moves uses `validate_change()` and depends on precise overlap checks.
- The psABI compatibility code intentionally emits one diagnostic per type UID for zero-width bit-field and C++17 empty-base ABI changes. Altering those paths can produce either noisy diagnostics or silent ABI incompatibilities.
- EABI float varargs uses a custom `va_list` layout and downcounting offsets for GPR/FPR save areas. The register-save setup, `va_start`, and `va_arg` gimplification must remain in lockstep.
- MIPS16 hard-float call stubs are handwritten assembly and depend on old-ABI assumptions, `$18` clobber modeling, delay-slot-friendly ordering, local aliases, and libgcc helper names. Inconsistent function declarations can make the generated per-object stubs ambiguous.
- Lazy-binding call support depends on `$gp` validity, GOT version use, and whether a sibcall can safely enter a stub. Incorrect function usage notes can lead to register allocation or call-clobber bugs.
- Cost estimates are used by generic optimizers and combine/reload decisions. Underestimating constants, memory, or split moves can make GCC choose forms that this backend later has to repair or cannot legally emit.

## Unresolved Cross-Chunk References

- Target hook registration for many functions defined here is outside this chunk, so this report identifies likely hook roles from function names and comments rather than the final `TARGET_*` binding table.
- Initialization of `mips_cost`, CPU option selection, `mips_split_p`, `mips_split_hi_p`, `mips_use_pcrel_pool_p`, relocation string arrays, compression target globals, and register-mode tables happens later.
- Prologue/epilogue code that consumes interrupt attributes, `mips_epilogue`, MIPS16 FPR-return `$18` clobber notes, varargs save sizes, and GP restore logic is outside this range.
- Builtin registration and expansion for MIPS builtins are not in this chunk, although builtin type enums, FP condition tables, and MIPS16 FCSR helpers appear here.
- `mips_output_jump()`, `mips_restore_gp_from_cprestore_slot()`, `mips_current_loadgp_style()`, block-move emitters, scheduling hooks, and final reorganization routines are referenced here but defined later.
- The assigned range stops at the beginning of the straight-line memory move section; the implementation of `cpymemsi`-related block moves and the rest of by-pieces behavior must be researched in the following chunk.


### chunk_d7303f70cd36_0002 lines 8474-16530

# Chunk Research: chunk_d7303f70cd36_0002

Source path: `sources/gcc/gcc/config/mips/mips.cc`  
Line range: 8474-16530

## Scope Summary

This chunk is a large middle slice of the GCC MIPS backend implementation. It starts at the block move expander and runs through the beginning of the MIPS builtin description table. The range covers target RTL expansion helpers, assembler operand and directive output, section and debug hooks, frame layout/prologue/epilogue generation, register-class and reload hooks, vector/libfunc support, branch and atomic LL/SC output, division output, scheduler hooks, prefetch cookies, and builtin declaration macros plus the first part of the builtin table.

Most APIs here are target hooks or helpers called by machine-description patterns in `mips.md` and related MIPS backend files. The code is stateful: it reads target feature macros, current-function state in `cfun->machine`, RTL global state, assembler output state, and scheduling DFA state.

## APIs And Major Functions

### Block Moves, Cache Sync, Atomics, And Bitfield Access

- `mips_block_move_straight`, `mips_adjust_block_mem`, `mips_block_move_loop`, and `mips_expand_block_move` implement constant-size `cpymemsi` expansion. Small copies are emitted inline, larger optimized copies use a loop, and unsupported MIPSr6 unaligned cases return false.
- `mips_expand_synci_loop` emits a runtime loop of `synci` instructions over an address range, using `rdhwr` to get the sync-cache step and skipping the loop when the range or step is zero.
- `mips_expand_atomic_qihi` lowers QI/HI atomics to containing SImode atomics by aligning the address down, calculating endian-sensitive shifts and masks, calling a supplied generator, then extracting the result if needed.
- `mips_get_unaligned_mem`, `mips_expand_ext_as_unaligned_load`, and `mips_expand_ins_as_unaligned_store` implement LWL/LWR/LDL/LDR and SWL/SWR/SDL/SDR expansion for byte-aligned but insufficiently aligned 32-bit and 64-bit fields.
- `mips_mem_fits_mode_p`, `mips_use_ins_ext_p`, `mask_low_and_shift_p`, `mask_low_and_shift_len`, and `and_operands_ok` are predicate helpers for machine-description constraints and combine patterns.

### Relocations And Operand Printing

- `mips_split_addresses_p` and `mips_init_relocs` initialize relocation policy arrays: `mips_split_p`, `mips_split_hi_p`, `mips_use_pcrel_pool_p`, `mips_hi_relocs`, and `mips_lo_relocs`.
- `mips_print_operand_reloc` prints high or low relocation wrappers for symbolic operands after classifying the expression.
- `mips_push_asm_switch`, `mips_pop_asm_switch`, and punctuation handling manage nested `.set noreorder`, `.set noat`, and `.set nomacro` blocks.
- `mips_init_print_operand_punct`, `mips_print_int_branch_condition`, `mips_print_float_branch_condition`, `mips_print_operand_punct_valid_p`, `mips_print_operand`, and `mips_print_operand_address` implement GCC's MIPS-specific `PRINT_OPERAND` and address formatting codes.

### Sections, Debug, And Assembly Declarations

- `mips_encode_section_info` marks function `SYMBOL_REF`s as long-call symbols when attributes or target options require it.
- `mips_select_rtx_section`, `mips_in_small_data_p`, and `mips_use_anchors_for_symbol_p` choose small-data sections and avoid anchors for GP-relative and PC-relative symbols.
- `mips_debugger_offset`, `mips_output_external`, `mips_output_filename`, `mips_output_dwarf_dtprel`, `mips_dwarf_register_span`, and `mips_dwarf_frame_reg_mode` implement debug and assembly output hooks.
- `mips_output_ascii`, `mips_output_tls_reloc_directive`, `mips_declare_object`, `mips_declare_common_object`, `mips_output_aligned_decl_common`, `mips_declare_object_name`, `mips_finish_declare_object`, and `mips_set_text_contents_type` emit target-specific object, common, TLS, text marker, and string directives.
- `mips_mdebug_abi_name`, `mips_file_start`, and `mips_code_end` emit ABI/module metadata at file start and finish MIPS16 helper stubs at file end.

### Frame, GP, Prologue, And Epilogue Handling

- `mips_set_frame_expr`, `mips_frame_set`, and `mips_add_cfa_restore` attach frame-related RTL and CFA notes.
- MIPS16e SAVE/RESTORE helpers include register range tables, `mips16e_find_first_register`, `mips16e_mask_registers`, `mips16e_collect_propagate_value`, `mips16e_collect_argument_save_p`, `mips16e_collect_argument_saves`, `mips16e_save_restore_reg`, `mips16e_build_save_restore`, `mips16e_save_restore_pattern_p`, `mips16e_add_register_range`, and `mips16e_output_save_restore`.
- GP analysis uses `mips16_cfun_returns_in_fpr_p`, `mips_find_gp_ref`, `mips_insn_has_inflexible_gp_ref_p`, `mips_cfun_has_inflexible_gp_ref_p`, `mips_insn_has_flexible_gp_ref_p`, `mips_cfun_has_flexible_gp_ref_p`, `mips_global_pointer`, and `mips_must_initialize_gp_p`.
- Register-save decisions use `mips_interrupt_extra_call_saved_reg_p`, `mips_cfun_call_saved_reg_p`, `mips_cfun_might_clobber_call_saved_reg_p`, and `mips_save_reg_p`.
- `mips_compute_frame_info` is the central frame layout routine. It calculates outgoing args, `$gp` save area, local area, saved GPR/FPR/accumulator/COP0 regions, varargs area, total frame size, and save offsets.
- Stack/frame hooks include `mips_current_loadgp_style`, `mips_frame_pointer_required`, `mips_can_eliminate`, `mips_initial_elimination_offset`, `mips_extra_live_on_entry`, `mips_return_addr`, `mips_set_return_address`, `mips_cfun_has_cprestore_slot_p`, `mips_get_cprestore_base_and_offset`, `mips_cprestore_address_p`, `mips_cprestore_slot`, `mips_save_gp_to_cprestore_slot`, and `mips_restore_gp_from_cprestore_slot`.
- Save/restore emitters include `mips_save_restore_reg`, `mips_for_each_saved_acc`, `mips_save_reg`, `umips_build_save_restore`, `mips_for_each_saved_gpr_and_fpr`, `mips_direct_save_slot_move_p`, and `mips_emit_save_slot_move`.
- Function output and stack probing are handled by `mips_output_cplocal`, `mips_output_function_prologue`, `mips_output_function_epilogue`, `mips_frame_barrier`, `mips_emit_loadgp`, `mips_emit_probe_stack_range`, `mips_output_probe_stack_range`, and `mips_refers_to_kernel_reg_p`.
- `mips_expand_prologue`, `mips_expand_epilogue`, `mips_epilogue_emit_cfa_restores`, `mips_epilogue_set_cfa`, `mips_restore_reg`, `mips_deallocate_stack`, `mips_expand_before_return`, and `mips_can_use_return_insn` generate the actual RTL prologue/epilogue and return sequences, including special interrupt-handler flows.

### Register Classes, Modes, Reload, And Vector Hooks

- `mips_hard_regno_mode_ok_uncached`, `mips_hard_regno_mode_ok`, `mips_hard_regno_rename_ok`, `mips_hard_regno_scratch_ok`, `mips_hard_regno_call_part_clobbered`, `mips_hard_regno_nregs`, `mips_class_max_nregs`, `mips_can_change_mode_class`, `mips_small_register_classes_for_mode_p`, `mips_mode_ok_for_mov_fmt_p`, and `mips_modes_tieable_p` define hard-register and mode compatibility.
- Reload and movement cost hooks include `mips_preferred_reload_class`, `mips_canonicalize_move_class`, `mips_move_to_gpr_cost`, `mips_move_from_gpr_cost`, `mips_register_move_cost`, `mips_register_priority`, `mips_memory_move_cost`, `mips_secondary_memory_needed`, `mips_secondary_reload_class`, and `mips_mode_rep_extended`.
- Mode/vector hooks include `mips_valid_pointer_mode`, `mips_vector_mode_supported_p`, `mips_scalar_mode_supported_p`, `mips_preferred_simd_mode`, `mips_autovectorize_vector_modes`, and `mips_init_libfuncs`.

### Branches, Atomic Output, Division, And Scheduling

- Label and branch output helpers include `mips_process_load_label`, `mips_load_label_num_insns`, `mips_output_load_label`, `mips_adjust_insn_length`, `mips_output_jump`, `mips_output_conditional_branch`, `mips_output_equal_conditional_branch`, and `mips_output_order_conditional_branch`.
- LL/SC and sync helpers include `mips_start_ll_sc_sync_block`, `mips_end_ll_sc_sync_block`, `mips_output_sync`, `mips_sync_insn1_template`, `mips_sync_insn2_template`, `mips_get_sync_operand`, `mips_process_sync_loop`, `mips_output_sync_loop`, and `mips_sync_loop_insns`.
- Arithmetic and bypass helpers include `mips_output_division`, `mips_msa_output_division`, `mips_msa_output_shift_immediate`, `mips_fmadd_bypass`, `mips_linked_madd_p`, and `mips_store_data_bypass_p`.
- Scheduler hooks and tuning helpers include the `mips_ls2` scheduler state, `mips_adjust_cost`, `mips_issue_rate`, `mips_ls2_init_dfa_post_cycle_insn`, `mips_init_dfa_post_cycle_insn`, `mips_ls2_dfa_post_advance_cycle`, `mips_dfa_post_advance_cycle`, `mips_multipass_dfa_lookahead`, ready-queue helpers, MACC-chain helpers, VR4130 helpers, 74K AGEN helpers, `mips_sched_init`, `mips_sched_reorder`, `mips_sched_reorder2`, `mips_ls2_variable_issue`, and `mips_variable_issue`.
- `mips_prefetch_cookie` and `mips_loongson_ext2_prefetch_cookie` map GCC prefetch locality/write operands to MIPS prefetch hint operands.

### Builtin Declaration Region

The tail of this chunk starts the builtin infrastructure:

- Availability bit flags and `AVAIL_*` macros define target-feature predicates for builtin availability.
- `struct mips_builtin_description` records instruction code, FP comparison condition, exported builtin name, expansion kind, function type, availability predicate, and purity.
- `MIPS_BUILTIN`, `DIRECT_BUILTIN`, `DIRECT_BUILTIN_PURE`, comparison macros, DSP/Loongson/MSA/MIPSr6 builtin macros, and many `CODE_FOR_*` remappings prepare the `mips_builtins[]` table.
- The visible part of `mips_builtins[]` begins with FCSR, paired-single, MIPS-3D, DSP, DSPR2, Loongson, cache, and the first MSA entries. The table continues after this chunk.

## Control Flow

Block-copy expansion first rejects nonconstant lengths and unsupported unaligned MIPSr6 copies. It then emits straight-line moves for small copies or a counted loop when optimizing. Straight-line moves choose chunk width from ISA unaligned access support, LWL/LWR availability, and source/destination alignment, then loads all chunks into temporaries before storing them.

Unaligned load/store expansion validates bit width and byte alignment, rejects naturally aligned fields, derives left/right byte references based on endianness, and emits paired left/right instructions. The 64-bit destination case for 32-bit extraction uses an SImode temporary before sign or zero extension.

Relocation initialization is a target-option decision tree. It selects split forms and relocation strings from ABI, explicit-relocs, PIC, MIPS16 PC-relative loads, NewABI, XGOT, TLS, and GP-relative settings. Operand printing then relies on those arrays being initialized.

Frame computation is mostly linear but has many feature branches. It initializes interrupt-handler metadata, computes outgoing argument and cprestore areas, chooses a function-local GP register, accumulates save masks for GPR/FPR/accumulator/COP0 state, optionally expands MIPS16e save masks, applies old-ABI frame-header optimization when all restrictions hold, and derives offsets relative to the final frame.

Prologue expansion commits to GP initialization when existing insns need it, probes stack pages if requested, allocates enough stack to reach save slots, emits special interrupt prologue code when needed, saves registers, allocates the remainder of the frame, sets the hard frame pointer, emits loadgp/cprestore setup, updates interrupt status late in the sequence, and blocks scheduling before profiling.

Epilogue expansion mirrors the frame split: optionally returns directly, handles MIPS16 FPR return helpers, deallocates part of the frame, restores saved registers, restores COP0 state for interrupt handlers, handles `jraddiusp` opportunities, applies EH return stack adjustment, emits return/eret/deret, and inserts interrupt-disable instructions before the first kernel-register use when interrupts were re-enabled.

Branch output uses instruction length to choose between a direct conditional branch and a long-branch sequence. Long conditional branches emit an inverted branch to a local label, handle delay-slot ownership, then jump to the real target either directly, through absolute branch forms, or by loading the label into `$at`.

LL/SC output is generated twice from the same builder: once to print the assembly and once to count instructions. `mips_process_sync_loop` constructs a multi-insn sequence with optional release/acquire barriers, LL/LLD, compare-and-exit checks, value computation through attribute-selected templates, SC/SCD retry branch, optional result update, and labels.

Scheduler control flow is driven by target tuning. The ready queue can be reordered for MACC chains before reload, VR4130 alignment behavior after reload, and 74K load/store grouping. Loongson 2E/2F scheduling keeps round-robin ALU/FALU dispatch state in `mips_ls2`.

The builtin section has preprocessor and macro expansion flow rather than runtime control flow. Availability predicates combine compile-time target flags into bitmasks used later by builtin initialization and expansion code outside this chunk.

## State And Invariants

- `cfun->machine->frame` is the primary frame-layout state. Its masks, save offsets, total size, hard-frame-pointer offset, cprestore size, and special interrupt counts are populated by `mips_compute_frame_info` and consumed throughout prologue/epilogue and printing code.
- `cfun->machine->global_pointer`, `must_initialize_gp_p`, and `must_restore_gp_when_clobbered_p` control ghost GP moves, cprestore slot setup, loadgp expansion, and later reorganization.
- `mips_hi_relocs`, `mips_lo_relocs`, `mips_split_p`, `mips_split_hi_p`, and `mips_use_pcrel_pool_p` are global relocation policy tables reset by `mips_init_relocs`.
- `mips_noreorder`, `mips_noat`, and `mips_nomacro` keep nesting counts for assembler `.set` switches. Operand punctuation can mutate these states during final output.
- `mips_branch_likely` affects branch and sync-loop output, especially delayed slots and R10000 LL/SC errata workarounds.
- `mips_epilogue` stores pending CFA restores and current CFA base/offset while epilogue RTL is emitted.
- `mips_gnu_local_gp` caches the `__gnu_local_gp` symbol used by absolute GP loading.
- `mips_ls2`, `mips_macc_chains_last_hilo`, `vr4130_last_insn`, and `mips_last_74k_agen_insn` are scheduler state variables that persist across hook calls within a scheduling pass.
- `speculation_barrier_libfunc` is initialized in `mips_init_libfuncs`; many other libfunc names are installed conditionally for VR4120 and MIPS16 hard-float support.
- The MIPS16e SAVE/RESTORE invariant is that saving any member of the `$s2..$s8` or `$a0..$a3` ranges requires saving all later registers in that encoded range. `mips16e_mask_registers` enforces this for frame masks and pattern validation checks it.
- Frame-related save instructions must be annotated accurately for unwinding. Helpers use `RTX_FRAME_RELATED_P`, `REG_FRAME_RELATED_EXPR`, `REG_CFA_RESTORE`, and `REG_CFA_DEF_CFA` notes to maintain debugger/unwinder state.
- Register mode predicates assume ABI-specific FPR pairing, FPXX/FP64A restrictions, MSA register width, HI/LO pairing behavior, and accumulator register layout.

## Dependencies

This chunk depends heavily on definitions outside the requested range:

- Target feature macros and globals such as `TARGET_MIPS16`, `TARGET_MICROMIPS`, `TARGET_EXPLICIT_RELOCS`, `TARGET_NEWABI`, `TARGET_ABICALLS`, `TARGET_FLOATXX`, `TARGET_MSA`, `mips_abi`, `mips_isa_rev`, `mips_tune`, `mips_arch_info`, and many processor tuning predicates are defined or initialized elsewhere.
- RTL constructors and emitters such as `emit_insn`, `emit_jump_insn`, `gen_*` pattern functions, `gen_rtx_*`, `mips_emit_move`, `mips_emit_binary`, `mips_force_binary`, `mips_add_offset`, `mips_subword`, and `mips_multi_*` are either generated from `.md` files or defined earlier in `mips.cc`.
- ABI, register, and frame constants such as `GP_REG_FIRST`, `FP_REG_FIRST`, `RETURN_ADDR_REGNUM`, `PIC_OFFSET_TABLE_REGNUM`, `MIPS_MAX_FIRST_STACK_STEP`, `MIPS_GP_SAVE_AREA_SIZE`, `REG_PARM_STACK_SPACE`, and `MAX_FPRS_PER_FMT` are declared in headers or earlier target code.
- Symbol classification and address helpers from earlier chunks, including `mips_classify_symbolic_expression`, `mips_classify_address`, `mips_strip_unspec_address`, `mips_small_data_pattern_p`, `mips_dangerous_for_la25_p`, and `mips_split_plus`, are used extensively.
- GCC core state such as `cfun`, `crtl`, `current_function_decl`, `reload_completed`, `epilogue_completed`, `frame_pointer_needed`, `flag_pic`, `flag_stack_check`, `flag_stack_clash_protection`, `asm_out_file`, `final_sequence`, and `df_regs_ever_live_p` drives decisions.
- Machine-description attributes such as `get_attr_type`, `get_attr_got`, `get_attr_length`, `get_attr_hazard`, `get_attr_sync_*`, `get_attr_vr4130_class`, and `get_attr_may_clobber_hilo` are generated from MIPS `.md` files.
- The builtin table relies on enums and type descriptors such as `enum mips_builtin_type`, `enum mips_function_type`, `enum mips_fp_condition`, `MIPS_FP_CONDITIONS`, and many `CODE_FOR_*` values defined in generated or earlier files.

## Risks And Edge Cases

- The line range starts at a function boundary but ends inside the very large `mips_builtins[]` initializer. The builtin table is incomplete in this chunk.
- Many helpers assume frame information has already been computed. Comments around `mips_compute_frame_info` describe a known race risk where GP analysis may recognize predicates that need cprestore offsets before the full frame is initialized.
- GP handling is deliberately deferred through ghost moves. Incorrectly setting `must_initialize_gp_p` or splitting ghost instructions too early or too late can break long branches, cprestore reloads, or call-clobbered GP behavior.
- Interrupt handler prologues and epilogues manipulate COP0 Status/EPC, kernel registers, shadow register sets, and interrupt masks. Scheduling or CFA mistakes in this area can be correctness-critical and hard to test.
- MIPS16 and MIPS16e paths have several architectural gaps: MIPS16 stack probing is rejected, MIPS16 cannot directly restore `$31` in one path, and SAVE/RESTORE encoding constraints force extra registers to be saved.
- Unaligned access expansion depends on ISA support, endian layout, and memory alignment metadata. Wrong `MEM_ALIGN` or `MEM_SIZE` handling can select invalid LWL/LWR or store sequences.
- Operand punctuation has side effects on assembler state. Missing a matching punctuation code or leaving a `.set` nesting level unbalanced would corrupt subsequent assembly output.
- Long branch output manually consumes or deletes delay-slot instructions from `final_sequence`; mistakes can duplicate, drop, or execute delay-slot code on the wrong path.
- Atomic LL/SC output reuses `$at` and explicitly opens `.set noat`, `.set noreorder`, and `.set nomacro` blocks. It also varies barriers by memory model and CPU errata. Incorrect branch-likely handling can break atomic result computation.
- Register-mode hooks encode subtle ABI restrictions: FPXX odd FPR clobbering, FP64A odd single-precision denial, MSA partial clobbers, HI/LO pairing, and big-endian paired FPR DWARF ordering.
- Scheduler helpers are tuning-specific and stateful across issued instructions. Mis-updating `mips_ls2`, `vr4130_last_insn`, or `mips_last_74k_agen_insn` changes generated schedule quality and may violate DFA assumptions.
- `mips_fmadd_bypass` appears to assign `REG_P(...)` boolean results to `dst_reg` and `src_reg`, then compares them. If intentional, it only distinguishes register/non-register operands; if it meant register numbers, that is a suspicious local detail worth checking against surrounding scheduler use.

## Unresolved Cross-Chunk References

- The functions that call many public helpers in this range are mostly outside this chunk: machine-description expanders/output templates, target hook registration, builtin initialization/expansion, and reorg passes appear before or after this slice.
- `mips_emit_move`, `mips_emit_save_slot_move` dependencies, symbol/address classification helpers, argument handling, call expansion, MIPS16 stub construction, and many constants are defined before line 8474.
- The end of the builtin table and the code that initializes, looks up, and expands builtins start after line 16530.
- Later reorganization code decides whether ghost GP instructions must be expanded for long branches; this is referenced by comments here but implemented after this chunk.
- Later final-prescan/postscan hooks interact with operand punctuation and assembler switch state; they are outside this range.
- Later microMIPS save/restore, load-store pair, trampoline, vector permutation, sanitizer, and target hook registration code consumes register, vector, scheduler, and builtin state established or described here.


### chunk_c1dbd3cd2614_0003 lines 16531-23696

# Chunk Research: chunk_c1dbd3cd2614_0003

Source path: `sources/gcc/gcc/config/mips/mips.cc`  
Line range: 16531-23696

## Scope

This chunk covers the later half of the MIPS backend implementation. It starts inside the MIPS SIMD Architecture builtin descriptor table, then implements builtin type/declaration/expansion hooks, MIPS16 inline constant pools, R10000 cache-barrier reorganization, PIC call annotation, instruction hazard and machine reorg passes, C++ thunk emission, compression-mode switching, target option override and register usage setup, microMIPS helpers, trampoline/profiler/PCH/vector helpers, MSA vector expansion, target ABI/class hooks, and finally the `targetm` hook table initialization.

## APIs And Hook Implementations

- `mips_init_builtins`, `mips_builtin_decl`, `mips_builtin_vectorized_function`, and `mips_expand_builtin` implement the target builtin lifecycle. They register available entries from `mips_builtins`, cache declarations in `mips_builtin_decls`, map instruction codes through `mips_get_builtin_decl_index`, expose target builtin declarations, vectorize scalar `sqrt`/`sqrtf` to MSA `fsqrt`, and expand calls through type-specific dispatch.
- `mips_expand_builtin_insn` is the central builtin RTL adapter. It rewrites operands for Loongson immediates, MSA immediate vectors, fill/insert/interleave/shuffle patterns, fused multiply-add operand order, dot-product in/out operands, and branch/test forms before calling `maybe_expand_insn`.
- `mips_expand_builtin_compare_1`, `mips_expand_builtin_direct`, `mips_expand_builtin_movtf`, `mips_expand_builtin_msa_test_branch`, `mips_builtin_branch_and_move`, `mips_expand_builtin_compare`, and `mips_expand_builtin_bposge` build comparison, conditional move, MSA test-branch, and DSP position comparison RTL sequences.
- MIPS16 constant-pool APIs are `mips16_add_constant`, `mips16_emit_constants_1`, `mips16_emit_constants`, `mips16_insn_length`, `mips16_rewrite_pool_constant`, `mips16_rewrite_pool_refs`, and `mips16_lay_out_constants`.
- R10K speculation protection is implemented by `r10k_simplify_address`, `r10k_uncached_address_p`, `r10k_safe_address_p`, `r10k_safe_mem_expr_p`, `r10k_needs_protection_p_1`, `r10k_needs_protection_p_store`, `r10k_needs_protection_p_call`, `r10k_needs_protection_p`, `r10k_protected_bb_p`, and `r10k_insert_cache_barriers`.
- PIC call relaxation helpers are `mips_call_expr_from_insn`, `mips_pic_call_symbol_from_set`, `mips_find_pic_call_symbol`, `mips_annotate_pic_call_expr`, public `mips_get_pic_call_symbol`, and `mips_annotate_pic_calls`.
- Pipeline simulation helpers are `mips_sim_reset`, `mips_sim_init`, `mips_sim_next_cycle`, `mips_sim_wait_reg`, `mips_sim_wait_regs_1`, `mips_sim_wait_regs`, `mips_sim_wait_units`, `mips_sim_wait_insn`, `mips_sim_record_set`, `mips_sim_issue_insn`, `mips_sim_issue_nop`, `mips_sim_finish_insn`, and `mips_seq_time`.
- Late RTL reorg APIs include `mips_set_fast_mult_zero_zero_p`, `mips_set_tuning_info`, `mips_expand_to_rtl_hook`, `vr4130_avoid_branch_rt_conflict`, `vr4130_align_insns`, `mips_reorg_process_insns`, `mips_expand_ghost_gp_insns`, `mips_df_reorg`, `mips16_split_long_branches`, `mips_insert_insn_pseudos`, `mips_reorg`, `mips_machine_reorg2`, and pass factory `make_pass_mips_machine_reorg2`.
- `mips_output_mi_thunk` implements `TARGET_ASM_OUTPUT_MI_THUNK` by generating RTL for `this` adjustment, optional vcall offset load, direct sibcall or indirect jump, then running final assembly output for the thunk.
- `mips_set_compression_mode` and `mips_set_current_function` switch between base, MIPS16, and microMIPS target globals and mode flags on a per-function basis.
- `mips_option_override`, `mips_conditional_register_usage`, `mips_eh_uses`, `mips_epilogue_uses`, `mips_final_prescan_insn`, and `mips_final_postscan_insn` implement major target option validation/defaulting, register availability, EH/epilogue liveness, and final assembler scan behavior.
- microMIPS and MIPS pattern helpers include `mips_mulsidi3_gen_fn`, `umips_save_restore_pattern_p`, `umips_output_save_restore`, `mips_load_store_bonding_p`, `umips_load_store_pair_p`, `umips_output_load_store_pair`, `umips_movep_target_p`, `mips_trampoline_code_size`, `mips_trampoline_init`, `mips_function_profiler`, `mips_shift_truncation_mask`, and `mips_prepare_pch_save`.
- Vector and MSA helper APIs include `mips_vectorize_vec_perm_const`, `mips_expand_msa_reduc`, `mips_sched_reassociation_width`, `mips_expand_vec_unpack`, `mips_msa_vec_parallel_const_half`, `mips_msa_shf_i8`, `mips_expand_vi_broadcast`, `mips_gen_const_int_vector`, `mips_gen_const_int_vector_shuffle`, `mips_expand_vector_init`, `mips_expand_vec_reduc`, `mips_expand_vec_minmax`, `mips_expand_msa_cmp`, `mips_expand_vec_cmp_expr`, and `mips_expand_vec_cond_expr`.
- Final target hooks in this chunk include case threshold, floating environment atomic expansion, spill/allocation class adjustment, promotion, noop truncation, constant alignment, ASan shadow offset, starting frame offset, file end, long-double mode selection, bit-clear detection, patchable entry no-op, and the `struct gcc_target targetm = TARGET_INITIALIZER` hook table.

## Control Flow

Builtin control starts from `TARGET_INIT_BUILTINS`, which walks `mips_builtins` and registers only entries whose availability predicate returns nonzero. Later, `TARGET_EXPAND_BUILTIN` decodes the machine function code, rejects unsupported MIPS16 uses, dispatches by `mips_builtin_type`, prepares operands from `CALL_EXPR_ARG`, performs MIPS-specific operand normalization, and finally emits the matching `.md` pattern.

MIPS16 constant layout runs late over the RTL stream. It optionally splits instructions, scans each useful insn for pool references, rewrites constant-pool addresses to local labels, tracks instruction addresses and maximum reachable pool address, inserts an explicit jump-around barrier if no natural barrier appears in time, emits sorted/aligned constants at a barrier, and emits a final pool at function end.

The R10K barrier path is CFG and DF driven. It builds def-use chains, simplifies addresses through single definitions and notes, classifies stack/static/uncached memory as safe, scans blocks in reverse postorder, tracks whether predecessor regions are protected, and inserts `gen_r10k_cache_barrier` before the first unsafe access in an unprotected region. Calls reset protection because callees need not protect return paths.

PIC call annotation also depends on DF chains. It finds indirect `CALL` RTX expressions, traces the register holding the call address back through symbol loads, `%call16` unspecs, notes, or one simple copy, requires all reaching definitions to agree, then stores the symbol in an `UNSPEC_CALL_ATTR` wrapped around the call's args-size operand.

Machine reorg is split across two passes. `mips_reorg` handles MIPS16 pool layout and optional DF-based PIC/R10K work before delay-slot scheduling. `mips_machine_reorg2` then processes hazards, optional VR4130 alignment, ghost GP expansion for long branches, MIPS16 long-branch splitting, and `.insn` pseudo insertion.

`mips_reorg_process_insns` forces final splitting, recalculates branch lengths, records all `LO_SUM` uses, then walks instructions again to delete or nop orphaned high-part relocations, break delay-slot sequences when compact-branch forbidden-slot or P6600 branch-prediction hazards benefit, insert hazard nops for HILO/load/forbidden-slot cases, and update `cfun->machine->all_noreorder_p`.

Option override control is a long validation/defaulting sequence. It normalizes compression state, architecture/tune/ISA/ABI/register-size/FPU options, feature dependencies such as MSA, DSP, Loongson, paired-single, PIC/abicalls, branch-likely, explicit relocations, and errata flags, then initializes operand punctuation, DWARF register mappings, hard-register mode caches, machine status allocator, and target globals.

Vector permutation control first canonicalizes one-vector versus two-vector selectors, then tries generic `vec_select`/`vec_concat`, swapped operands, Loongson even/odd, Loongson `pshufh`, Loongson byte broadcast, and MSA shuffle forms. In test mode it emits into a temporary sequence with raw virtual registers and discards the sequence after recognition.

## State And Data

- `mips_builtins` is a static descriptor table whose visible portion in this chunk contains many MSA operations and MIPSr6 scalar FP builtins. Entries encode name, availability, builtin kind, function type, instruction code, purity, and optional condition.
- `mips_builtin_decls` and `mips_get_builtin_decl_index` are GTY roots used by builtin registration, vectorization, and FENV expansion.
- `mips16_constant` and `mips16_constant_pool` are transient pool-list structures allocated with `XNEW` and released after constant emission.
- R10K analysis reads `cfun->machine->frame`, DF use-def chains, dominance info, block predecessor edges, MEM metadata, and target option `mips_r10k_cache_barrier`.
- PIC call annotation mutates existing call RTL by replacing an args-size operand with an `UNSPEC_CALL_ATTR`; later `mips_get_pic_call_symbol` reverses that encoding for output patterns.
- `mips_sim` stores DFA state, issue rate, current cycle, remaining issue slots, and last setter/time for each hard register. It temporarily writes global scheduler `curr_state` and uses global `mips_sim_insn`.
- Reorg mutates RTL instruction chains heavily: splitting, adding nops/barriers/labels/jumps, deleting insns, moving delay-slot sequence members, changing patterns to `gen_nop`, and changing function machine flags.
- `old_compression_mode`, `mips16_globals`, `micromips_globals`, `mips_base_*` flags, `target_flags`, and selected `targetm` fields hold compression-mode and option-derived target state.
- `mips_hard_regno_mode_ok_p`, `mips_dwarf_regno`, `fixed_regs`, `call_used_regs`, and register-class bitsets are initialized or modified in option/register-usage hooks.
- Vector helpers use fixed maximum selector length `MAX_VECT_LEN == 16`, temporary RTL sequences, forced vector registers, const vectors, endian-dependent element numbering, and MSA/Loongson feature predicates.

## Dependencies

This chunk depends on earlier definitions of enums, macros, target flags, builtin descriptor macros, builtin availability predicates, CPU tables, ABI constants, register numbers/classes, MIPS symbol classification, call/address emitters, cost/scheduler helpers, prologue/frame helpers, and target hook helpers. It also depends on generated instruction pattern functions and `CODE_FOR_*` IDs from MIPS `.md` files.

Important GCC middle-end/back-end dependencies include `tree` builtin APIs, RTL constructors and recognizers, `expand_operand`, `maybe_expand_insn`, `emit_*` routines, dataflow (`df_*`), dominance, CFG block/edge iteration, scheduler DFA APIs, `final`, assembler output hooks, register allocation hooks, vectorizer hooks, sanitizer and atomic FENV hooks, and GTY garbage collection.

The chunk includes `gt-mips.h` after defining `targetm`, so GC metadata generation for GTY-marked globals and types is a cross-file/generated dependency.

## Risks And Edge Cases

- Builtin expansion is sensitive to descriptor-table order, generated instruction codes, operand counts, and immediate ranges. A mismatched MSA builtin signature can trigger ICEs via `gcc_assert`, emit wrong operand order, or degrade diagnostics to generic "invalid argument" errors.
- Several MSA immediate paths only range-check when the operand is already `CONST_INT_P`; nonconstant invalid arguments are left to `maybe_expand_insn`, so diagnostics depend on recognizer behavior.
- `mips_expand_builtin_insn` reports `error_opno` with 1-based wording that is manually assigned per transformed operand. The insert/insve cases set `error_opno = 2` while checking the index held in `ops[3]`, making the message semantics dependent on builtin argument ordering.
- MIPS16 pool layout approximates PC-relative reachability and padding. Incorrect instruction length estimates, missing barriers, or unexpected section partitioning can place pools out of range; the code explicitly disables some partitioning in MIPS16 mode elsewhere in this chunk.
- R10K safety proof is conservative and depends on DF precision, dominance, MEM_EXPR/MEM_OFFSET quality, and symbolic offset checks. False negatives add barriers; false positives would be speculation-safety bugs.
- PIC call annotation relies on args-size `UNSPEC` overloading. Any pattern that assumes the original args-size operand before calling `mips_get_pic_call_symbol` would misinterpret call attributes.
- Late reorg mutates instruction streams after scheduling. Breaking `SEQUENCE`s, deleting high relocations, and inserting nops can invalidate assumptions from earlier passes; the code compensates by rescanning and reprocessing newly introduced insns.
- `mips_break_sequence` removes a `SEQUENCE` and re-adds member insns directly. Correctness depends on those insns being safe to detach and on labels/barriers/debug notes around the sequence not needing special handling.
- `mips_option_override` has many interacting feature constraints. New ISA or ABI flags must be threaded through this function, compression-mode restore logic, register usage, and hook availability consistently.
- Trampoline generation emits raw instruction words and rearranges the last two instructions for compact-branch targets. It depends on exact instruction encodings, pointer size, load-delay behavior, cache flushing, and delay-slot availability.
- Vector permutation expansion may emit trial insns and remove them on failed recognition. Missing cleanup in a new path could leave stray RTL in test mode or after failed pattern matching.
- `mips_bit_clear_info` and `mips_bit_clear_p` shift `1 << shift` through word-size loops. The current functions constrain practical use to SI/VOID modes, but widening the accepted modes without revisiting shift width would be risky.

## Unresolved Cross-Chunk References

- The start of the `mips_builtins` table, the `mips_builtin_description` structure, `mips_builtin_type`, availability functions such as MSA/MIPSr6 predicates, and `MIPS_*_FTYPE_*` enum generation are defined before this chunk.
- Most called MIPS backend helpers are outside this chunk: address classification, symbol relocation helpers, call loading, frame layout, prologue/epilogue support, scheduler cost hooks, register class predicates, vector mode support predicates, and assembler text-content helpers.
- Generated `.md` patterns such as `gen_msa_*`, `gen_loongson_*`, `gen_r10k_cache_barrier`, `gen_consttable*`, `gen_indirect_jump_and_restore`, and recognizer attributes like `get_attr_hazard`, `get_attr_compact_form`, `get_attr_length`, and `get_attr_jal` are not visible in this source chunk.
- Target option variables/macros such as `TARGET_MIPS16`, `TARGET_CB_MAYBE`, `ISA_HAS_MSA`, `TARGET_ABICALLS`, `TARGET_EXPLICIT_RELOCS`, `mips_abi`, `mips_arch_info`, and many mask constants are declared or generated elsewhere.
- The final `TARGET_*` hook mapping references many functions implemented in earlier chunks, including prologue/epilogue output, address legitimacy, argument passing, costs, scheduler hooks, TLS, section info, DWARF helpers, and register allocation hooks.
- The chunk ends with `#include "gt-mips.h"`, whose generated content and any GC root implications are outside this line range.

