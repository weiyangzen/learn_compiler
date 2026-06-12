# Chunk Research: chunk_456de0213156_0001

Source: `sources/gcc/gcc/config/s390/s390.cc`
Line range: 1-8898

## Scope

This chunk is the opening and first large implementation section of the GCC S/390 backend. It defines processor costs and the processor table, initializes machine/builtin state, implements builtin expansion, condition-code selection and canonicalization, address decomposition and legitimacy, reload and PIC/TLS address lowering, block/string RTL expansion, vector compare/selection/init helpers, small-mode atomic lowering, spaceship expansion, DWARF/debug address hooks, and early assembler output helpers through `s390_output_addr_const_extra`.

## APIs and Entry Points

- Target/global data:
  - `processor_costs`, `z900_cost` through `zEC12_cost`, and `processor_table[]` define CPU tuning metadata used by cost and option code.
  - Scheduler globals `last_scheduled_insn`, `last_scheduled_unit_distance`, `fxd_longrunning`, and `fpd_longrunning` are declared here but primarily consumed by later scheduling code outside this chunk.
  - `struct s390_address` is the local canonical representation for S/390 addresses: base, index, displacement, pointer marker, and literal-pool marker.
  - Frame-layout accessor macros depend on `cfun->machine->frame_layout` fields initialized and finalized by later frame code.
  - Indirect-branch thunk masks and label/name arrays are declared for later thunk generation outside this chunk.

- Register/frame helpers:
  - `s390_restore_gpr_p`, `s390_preserve_gpr_arg_in_range_p`, `s390_preserve_gpr_arg_p`, and `s390_preserve_fpr_arg_p` query frame-layout and argument-preservation state.
  - `s390_return_addr_from_memory()` checks whether the return register is saved to stack via `cfun_gpr_save_slot`.
  - `s390_atomic_align_for_mode()` returns bit-size alignment for atomics.
  - `s390_init_machine_status()` allocates zeroed `machine_function`.
  - `regclass_map[]` maps hard registers to smallest register class.

- Builtins and attributes:
  - `s390_init_builtins()` constructs builtin types/function types and registers builtin decls from `s390-builtin-types.def` and `s390-builtins.def`.
  - `s390_const_operand_ok()` validates immediate builtin operands based on encoded operand flags.
  - `s390_expand_builtin()` lowers supported builtins to generated machine patterns, checks target feature flags, coerces operands, handles pointer arguments as MEMs, and handles vector element-selector masking.
  - Attribute handlers validate `hotpatch`, `s390_vector_bool`, and indirect-branch/function-return string attributes; `s390_attribute_table` exposes them.
  - `s390_check_type_for_vector_abi()` recursively marks old/new vector ABI use based on argument/return/type structure exposure.

- Condition code and comparison APIs:
  - `s390_cc_modes_compatible()`, `s390_match_ccmode_set()`, and `s390_match_ccmode()` validate CC producer/consumer mode compatibility.
  - `s390_tm_ccmode()` recognizes test-under-mask comparison forms.
  - `s390_select_ccmode()` maps RTL comparison code and operands to S/390 CC modes.
  - `s390_canonicalize_comparison()` rewrites comparisons to forms more likely to match efficient S/390 patterns.
  - `s390_emit_compare()`, `s390_emit_compare_and_swap()`, and `s390_emit_jump()` emit RTL compare, compare-and-swap, and branch forms.
  - `s390_branch_condition_mask()`, `s390_compare_and_branch_condition_mask()`, and `s390_branch_condition_mnemonic()` map CC conditions to mask/mnemonic encodings.

- Bitmask, constant, and logical helpers:
  - `s390_extract_part()`, `s390_single_part()`, `s390_contiguous_bitmask_nowrap_p()`, `s390_contiguous_bitmask_p()`, and `s390_extzv_shift_ok()` classify immediate bit shapes.
  - `s390_constant_via_vgm_p()`, `s390_constant_via_vrepi_p()`, and `s390_constant_via_vgbm_p()` detect vector constants loadable via immediate vector facilities.
  - `s390_split_ok_p()`, `s390_overlap_p()`, `s390_offset_p()`, `s390_expand_logical_operator()`, `s390_logical_operator_ok_p()`, and `s390_narrow_logical_operator()` support move splitting, peephole overlap checks, and logical operation expansion/narrowing.

- Addressing, constraints, constants, and reload:
  - `s390_decompose_address()` and `s390_decompose_constant_pool_ref()` are central address parsers for base/index/displacement, literal-pool references, virtual/frame registers, and pool base substitution.
  - `s390_decompose_addrstyle_without_index()` and `s390_valid_shift_count()` validate address-like shift-count operands.
  - `s390_legitimate_address_without_index_p()`, `s390_loadrelative_operand_p()`, `s390_check_qrst_address()`, `s390_mem_constraint()`, `s390_O_constraint_str()`, and `s390_N_constraint_str()` implement machine constraints.
  - `s390_legitimate_constant_p()`, `s390_cannot_force_const_mem()`, `legitimate_reload_constant_p()`, `legitimate_reload_fp_constant_p()`, `legitimate_reload_vector_constant_p()`, and `s390_preferred_reload_class()` decide which constants are legal directly, in reload, or in literal pools.
  - `s390_check_symref_alignment()`, `s390_reload_larl_operand()`, `s390_reload_symref_address()`, `s390_secondary_reload()`, `s390_secondary_memory_needed()`, and `s390_secondary_memory_needed_mode()` handle secondary reloads, odd `larl` addends, vector displacement limits, symbolic memory, and GPR/FPR/VR moves.
  - `s390_expand_plus_operand()`, `s390_legitimate_address_p()`, `legitimate_la_operand_p()`, `preferred_la_operand_p()`, `s390_load_address()`, and `legitimize_reload_address()` perform LA/address repair and reload-time displacement splitting.
  - `s390_rel_address_ok_p()`, `legitimize_pic_address()`, `s390_get_thread_pointer()`, `s390_emit_tls_call_insn()`, `legitimize_tls_address()`, `emit_symbolic_move()`, and `s390_legitimize_address()` lower PIC/TLS symbolic addresses.

- Cost hooks:
  - `s390_register_move_cost()`, `s390_memory_move_cost()`, `s390_insn_cost()`, `s390_rtx_costs()`, `s390_address_cost()`, and `s390_builtin_vectorization_cost()` implement cost models keyed by target feature flags, processor costs, and RTL shape.

- Block/string expansion:
  - `s390_expand_cpymem()`, `s390_expand_movmem()`, `s390_expand_setmem()`, and `s390_expand_cmpmem()` generate inline RTL for `memcpy`, `memmove`, `memset`, and `memcmp` cases using MVC/XC/MVCLE/vector/Z15 instructions or loops.
  - `s390_emit_ccraw_jump()` emits raw-CC masked branches.
  - `s390_expand_vec_strlen()` and `s390_expand_vec_movstr()` generate z13 vector string scans/copies.

- Vector and arithmetic expansion:
  - `s390_expand_addcc()` lowers conditional increment/decrement using carry/borrow instructions.
  - `s390_expand_insv()` lowers bitfield insertion using immediate insert/store-under-mask/insert-under-mask/RISBG forms.
  - `s390_expand_cstoreti4()`, `s390_expand_vec_compare()`, `s390_expand_vec_compare_cc()`, `s390_reverse_condition()`, `s390_expand_vcond()`, `s390_expand_vec_init()`, `s390_expand_merge_perm_const()`, `s390_expand_merge()`, and `s390_build_signbit_mask()` cover vector comparisons, vector boolean CC consumption, vcond, vector initialization, merge permutes, and sign-bit masks.
  - `s390_expand_int_spaceship()` and `s390_expand_fp_spaceship()` lower C++20 three-way comparison forms.

- Atomic expansion:
  - `alignment_context`, `init_alignment_context()`, `s390_expand_mask_and_shift()`, `s390_two_part_insv()`, `s390_expand_cs_hqi()`, `s390_expand_cs_tdsi()`, `s390_expand_cs()`, `s390_expand_atomic_exchange_tdsi()`, and `s390_expand_atomic()` implement small-mode atomics by operating on aligned SImode words and fullword modes by direct compare-and-swap loops.

- Debug/assembly helpers:
  - `s390_label_align()`, `s390_got_symbol()`, `s390_output_dwarf_dtprel()`, `s390_dwarf_frame_reg_mode()`, optional `s390_mangle_type()`, `s390_libgcc_floating_mode_supported_p()`, and `s390_delegitimize_address()` provide alignment, GOT symbol, DWARF, ABI mangling, libgcc mode support, and debug address cleanup.
  - `print_addrstyle_operand()` and `print_shift_count_operand()` format non-memory address-style operands.
  - `s390_function_num_hotpatch_hw()`, `s390_asm_output_machine_for_arch()`, `s390_asm_output_function_prefix()`, `s390_asm_declare_function_size()`, `s390_asm_output_function_label()`, and `s390_output_addr_const_extra()` handle hotpatch labels, `.machine` output for function-specific targets, measured function sizes, and UNSPEC relocation suffixes.

## Control Flow

- Builtin expansion flows from frontend builtin decls to `s390_expand_builtin()`: it validates required ISA features from builtin flags, resolves the generated insn code, prepares a return target for non-void builtins, iterates arguments, validates immediate constraints, expands arguments to RTL, repairs modes/predicates, invokes the generated `GEN_FCN`, emits the pattern, and returns the target or zero.
- Comparison lowering is staged. `s390_select_ccmode()` chooses a CC mode from high-level comparison shape; `s390_canonicalize_comparison()` rewrites known forms before pattern matching; `s390_emit_compare()` either reuses an existing CC register expression or emits a compare; branch helpers then convert CC-mode/code pairs into masks and mnemonics.
- Address validation uses a shared decomposition path. `s390_decompose_address()` accepts only canonical base/index/displacement forms, handles literal-pool `SYMBOL_REF`s and `UNSPEC_LTREF`, marks pointer-typed addresses, and rejects out-of-range displacement or invalid symbolic displacement cases. Constraint and legitimacy hooks layer strict/non-strict register checks and short/long displacement rules on top.
- PIC and TLS lowering split symbolic addresses into direct PC-relative `larl` forms, GOT loads, GOT-relative constants in the literal pool, TLS calls to `__tls_get_offset`, or thread-pointer-relative arithmetic depending on symbol model, PIC level, z10 availability, and addend shape.
- Block operation expansion is threshold-driven. Constant small sizes become unrolled MVC/XC/vector stores; bounded variable sizes use execute or vector load/store-length forms; larger cases use MVCLE when enabled or counted 256-byte loops with optional z10 prefetch. `memmove` only handles bounded cases where direction can be selected cheaply.
- Vector compare/vcond expansion normalizes unsupported comparisons into supported compare, swap, or invert forms; vector boolean CC helpers choose producer and consumer CC modes and use load-on-condition style moves to materialize scalar booleans.
- Small QI/HI atomics align the target memory to an SImode word, build masks and shifts for the selected byte/halfword, and use SImode compare-and-swap loops. SI/DI/TI compare-and-swap paths use direct machine CS patterns, with a weak constant-compare optimization for z196.
- Assembler output helpers at the end are called by target hooks later in the file. Hotpatch label output emits pre-label NOP regions and repeated alignment before calling `assemble_function_label_raw`; function-specific target output pushes/pops assembler machine state around functions.

## State and Data Dependencies

- This chunk reads many target feature globals/macros: `TARGET_64BIT`, `TARGET_ZARCH`, `TARGET_Z10`, `TARGET_Z13`, `TARGET_Z15`, `TARGET_Z196`, `TARGET_ZEC12`, `TARGET_VX`, `TARGET_VXE`, `TARGET_VXE2`, `TARGET_VXE3`, `TARGET_HTM`, `TARGET_MVCLE`, `TARGET_EXTIMM`, `TARGET_LONG_DISPLACEMENT`, `TARGET_DFP`, `TARGET_TPF`, and function-specific target state.
- It mutates or reads function state through `cfun`, `crtl`, `cfun->machine`, `cfun->machine->frame_layout`, `cfun->machine->base_reg`, `cfun->machine->tbegin_p`, and `cfun->machine->has_landing_pad_p`.
- It relies on global compiler/reload state: `reload_in_progress`, `reload_completed`, `lra_in_progress`, `frame_pointer_needed`, `flag_pic`, `flag_vx_long_double_fma`, `flag_finite_math_only`, `optimize`, alignment flags, `s390_tune`, `s390_arch`, `s390_cost_pointer`, and PIC/TLS pseudo registers.
- Generated insn and predicate dependencies come from machine description output: `insn_data`, `CODE_FOR_*`, `gen_*` functions, constraints like `satisfies_constraint_*`, and macros/enums from S/390 headers and `.md` files.
- Builtin and type arrays depend on generated/definition files included in this chunk: `s390-builtins.h`, `s390-builtins.def`, and `s390-builtin-types.def`.
- Literal-pool and constant-pool behavior depends on later pool-management code outside this line range, especially `cfun->machine->base_reg` and `UNSPEC_LTREL_OFFSET` emission/printing.

## External Dependencies

- GCC core RTL, tree, GIMPLE, reload/LRA, optabs, alias, calls, varasm, diagnostic, scheduling, vectorization, and target hook infrastructure from the included GCC headers.
- S/390 backend headers and generated files: `tm_p.h`, `tm-constrs.h`, `insn-attr.h`, `s390-builtins.h`, `s390-builtins.def`, and `s390-builtin-types.def`.
- Assembler syntax support for `.machine`, `.machinemode`, relocation suffixes such as `@GOTENT`, `@GOT`, `@GOTOFF`, `@PLT`, `@TLSGD`, `@DTPOFF`, `@NTPOFF`, `@GOTNTPOFF`, and `@INDNTPOFF`.
- Runtime/linker TLS conventions, including `__tls_get_offset` and S/390 thread-pointer access.
- Later functions in this file provide referenced APIs such as `s390_hard_regno_nregs`, `s390_hard_regno_mode_ok`, `s390_load_got`, `s390_emit_call`, and scheduling/frame/prologue hooks.

## Risks and Invariants

- Address decomposition is a correctness-critical choke point. It assumes canonical RTL forms and carefully separates literal-pool references, GOT offsets, base/index roles, virtual frame registers, and displacement range handling. A missed canonical form can force reload failures or invalid assembly.
- 31-bit pointer semantics are subtle. `legitimate_la_operand_p()` and `preferred_la_operand_p()` must prove pointer-ness before using LA because 31-bit LA truncates arithmetic differently from full integer addition.
- PIC/TLS lowering is sensitive to `flag_pic`, z10 PC-relative support, addend parity, and symbol locality. Odd `larl` addends require explicit `larl` plus `la`, and large or non-local cases must not be forced into illegal literal-pool or displacement forms.
- Reload hooks encode several target-specific repair paths. Vector memory instructions only allow short displacement; symbolic memory references may require secondary address reloads; GPR/FPR/VR moves have mode- and CPU-specific bypasses. Incorrect class selection can create reload recursion or unrecognized reload patterns.
- Condition-code modes are heavily overloaded. Branch-mask mappings must match producer modes exactly; `s390_match_ccmode_set()` asserts that CC producer source/destination modes agree. Rewriting comparisons in `s390_canonicalize_comparison()` risks wrong-code if mode, NaN, volatility, or CC encoding assumptions are violated.
- Builtin expansion assumes a maximum of six arguments and that element selectors appear after the vector argument/return mode they select from. A FIXME notes this is convention-based rather than structurally enforced.
- Small QI/HI atomics operate by masking and compare-swapping a containing SImode word. Unknown alignment forces alias-set memory-barrier MEMs and dynamic address alignment; byte offset and shift calculations must match S/390 big-endian layout.
- Block/string expansions depend on exact execute-instruction length conventions, where many operands are `len - 1` and low 8 bits are intentionally used. Zero-length and one-byte cases are split out to avoid underflow or over-copy.
- Vector comparison CC materialization uses producer/consumer CC modes that intentionally invert all/any semantics for some comparison codes. Reversal must use `reverse_condition_maybe_unordered` for FP-producing modes.
- Hotpatch output duplicates alignment after pre-label NOPs. The code computes `function_alignment` but emits `align_functions.levels[0].log`; this is likely intentional local policy but is a point to verify with later hook setup and `FUNCTION_BOUNDARY`.
- `s390_check_type_for_vector_abi()` uses a static visited type set and early exits once `s390_vector_abi` is set. This avoids recursion but can make per-translation-unit ABI reporting stateful.

## Unresolved Cross-Chunk References

- Later lines define the target hook table that binds many static functions in this chunk to GCC target hooks; this chunk alone does not show all hook registrations.
- `s390_hard_regno_nregs()` and `s390_hard_regno_mode_ok()` are only declared/used in this chunk and implemented later. Costing, vector constant support, split decisions, and register class logic depend on their exact behavior.
- Frame layout fields used by `cfun_frame_layout` macros, argument preservation, return-address memory tests, and later prologue/epilogue generation are populated by later frame-analysis code outside this chunk.
- Literal-pool generation and base register selection are only partially visible. This chunk recognizes and prints literal-pool related UNSPECs, but pool allocation/chunking and `cfun->machine->base_reg` management occur after this range.
- Indirect branch thunk masks and labels are declared here, while thunk emission and function-return/indirect-branch policy enforcement appear later.
- `s390_load_got()` and `s390_emit_call()` are used by TLS lowering here but implemented later.
- Scheduler globals and cost data are initialized here, but scheduler scoring/reorder hooks are outside the chunk.
- `print_operand_address()` begins after `s390_output_addr_const_extra()` in the source and is outside this requested range, so final address assembly formatting behavior is not fully covered.
