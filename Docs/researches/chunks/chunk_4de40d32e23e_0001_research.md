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
