# Chunk Research: chunk_fe2b616d9996_0001

Source path: `sources/gcc/gcc/config/rs6000/rs6000.cc`  
Line range: 1-8388

## Scope

This chunk is the opening 8,388 lines of GCC's RS/6000 and PowerPC backend implementation. It establishes target-global state, processor cost tables, target hook bindings, CPU option normalization, hard-register and addressing-mode capability tables, vectorization costing, vectorized builtin selection, assembly file startup, constant synthesis helpers, vector constant/init/set/extract expansion helpers, ABI alignment helpers, small-data/direct-move predicates, and the start of quad load/store recognition.

The chunk ends inside `quad_load_store_p`, after the memory-to-register case has begun. The rest of quad load/store classification and all later backend support routines are outside this chunk.

## APIs And Entry Points

- Target hook wiring is defined by many `#undef TARGET_*` / `#define TARGET_*` assignments, mapping GCC backend hooks to RS/6000 functions such as `rs6000_option_override`, `rs6000_legitimate_address_p`, `rs6000_secondary_reload`, `rs6000_builtin_vectorization_cost`, `rs6000_vectorize_create_costs`, `rs6000_function_arg`, `rs6000_expand_builtin`, `rs6000_hard_regno_mode_ok`, and many others.
- Register and addressing table APIs in this chunk:
  - `rs6000_hard_regno_nregs_hook`, `rs6000_hard_regno_mode_ok`, `rs6000_modes_tieable_p`, `rs6000_hard_regno_call_part_clobbered`
  - `mode_supports_pre_incdec_p`, `mode_supports_pre_modify_p`, `mode_supports_vmx_dform`, `mode_supports_dq_form`
  - `rs6000_setup_reg_addr_masks`, `rs6000_init_hard_regno_mode_ok`
- Option and CPU setup APIs:
  - `rs6000_cpu_name_lookup`
  - `rs6000_option_override_internal`, called by `rs6000_option_override`
  - subtarget helpers including `darwin_rs6000_override_options`, `rs6000_linux64_override_options`, and `glibc_supports_ieee_128bit`
  - `rs6000_override_options_after_change`
- Vectorizer and loop cost APIs:
  - `rs6000_loop_align`
  - `rs6000_vector_alignment_reachable`
  - `rs6000_builtin_support_vector_misalignment`
  - `rs6000_builtin_vectorization_cost`
  - `rs6000_preferred_simd_mode`
  - `rs6000_vectorize_create_costs`
  - `rs6000_cost_data::{add_stmt_cost,finish_cost,density_test,update_target_cost_per_stmt,adjust_vect_cost_per_loop,determine_suggested_unroll_factor}`
  - `rs6000_loop_unroll_adjust`
- Builtin/vector library APIs:
  - `rs6000_builtin_vectorized_function`
  - `rs6000_builtin_vectorized_libmass`
- Assembly and machine selection APIs:
  - `rs6000_machine_from_flags`
  - `emit_asm_machine`
  - `rs6000_file_start`
- Constant and vector expansion APIs:
  - `direct_return`
  - `num_insns_constant`, with helpers `num_insns_constant_gpr` and `num_insns_constant_multi`
  - `const_vector_elt_as_int`, `easy_altivec_constant`, `gen_easy_altivec_constant`
  - `vspltis_shifted`, `xxspltib_constant_p`, `vspltisw_vupkhsw_constant_p`, `output_vec_const_move`
  - `rs6000_expand_vector_init`, `rs6000_expand_vector_set`, `rs6000_expand_vector_extract`
  - `rs6000_adjust_vec_address`, `rs6000_split_vec_extract_var`
- ABI/data-layout and operand predicates:
  - `rs6000_data_alignment`, `rs6000_slow_unaligned_access`
  - `rs6000_special_adjust_field_align`, `rs6000_special_round_type_align`, `darwin_rs6000_special_round_type_align`
  - `small_data_operand`, `gpr_or_gpr_p`, `direct_move_p`
  - `quad_address_p`, and the beginning of `quad_load_store_p`
- Debug helpers:
  - `rs6000_debug_reg_print`, `rs6000_debug_vector_unit`, `rs6000_debug_addr_mask`, `rs6000_debug_print_mode`, `rs6000_debug_reg_global`
  - debug hook pointers can replace normal cost/address/reload hook paths when debug options are enabled.

## Major State

This chunk defines or initializes much of the backend's process-wide mutable state:

- ABI and mode state: `rs6000_pmode`, `rs6000_pointer_size`, `dot_symbols`, `xcoff_tls_exec_model_detected`, `toc_initialized`, `need_toc_init`, `toc_label_name`, and ABI attribute flags such as `rs6000_passes_float`, `rs6000_passes_long_double`, `rs6000_passes_vector`, and `rs6000_returns_struct`.
- Register capability tables: `rs6000_hard_regno_mode_ok_p`, `rs6000_class_max_nregs`, `rs6000_hard_regno_nregs`, `rs6000_regno_regclass`, `reg_class_to_reg_type`, and `reg_addr`.
- Vector capability state: `rs6000_vector_unit`, `rs6000_vector_mem`, `rs6000_vector_align`, `rs6000_constraints`, and `rs6000_recip_bits`.
- Processor cost state: global `rs6000_cost` points at one of many static `processor_costs` records, selected by tuning CPU or size optimization.
- Target clone state: `rs6000_clone_map`, `tcb_verification_symbol`, `cpu_builtin_p`, and `rs6000_target_modify_macros_ptr`.
- TOC and section state: `toc_hash_table`, `toc_section`, and several `GTY` section pointers for read-only, private, TLS, and small-data sections.
- Vectorizer cost state: instances of `rs6000_cost_data` track per-loop statement/load/store counts, reduction pressure, extra constructor penalties, gather-load use, and whether vectorization performs non-memory vector work.
- Option state: `rs6000_option_override_internal` mutates `rs6000_isa_flags`, `rs6000_isa_flags_explicit`, `rs6000_cpu`, `rs6000_tune`, ABI variables, float128/long-double mode flags, PC-relative/prefixed/MMA/fusion flags, stack-protector TLS base/offset, reciprocal-control bits, debug hook replacements, and global GCC optimization parameters.

## Control Flow

Early file setup includes headers, fallback target macros, global variables, reciprocal option tables, clone ISA mappings, register-class abstractions, reload-address masks, processor cost records, function prototypes, TOC hash support, register-name tables, GNU attribute tables, and target hook assignments.

`rs6000_store_data_bypass_p` is a protective wrapper around the generic `store_data_bypass_p`. It first rejects malformed or unsupported `single_set`/`PARALLEL` producer-consumer shapes that could trigger assertions in the generic helper, then delegates to the generic bypass predicate.

Register initialization flows through `rs6000_init_hard_regno_mode_ok`. It assigns register classes, maps GCC register classes into simpler reload register types, clears vector/reload/constraint tables, selects vector arithmetic and memory units by target feature bits, installs reload helper insn codes for vector/scalar modes, computes hard-register register counts and mode validity, computes `CLASS_MAX_NREGS`, derives reciprocal-estimate availability/auto-use bits, calls `rs6000_setup_reg_addr_masks`, and optionally dumps debug register/cost state.

`rs6000_setup_reg_addr_masks` loops over machine modes and reload register classes. It decides whether each class can hold a mode, whether the mode is single-register/indexed or multi-register, whether update addressing is legal, whether offset/DQ-form/vector aligned addressing is legal, and stores a combined `RELOAD_REG_ANY` mask. These masks drive later legitimate-address, secondary-reload, and quad-address logic.

`rs6000_option_override_internal` is the main target-configuration control path. It records explicit user options, sets pointer mode/size, chooses CPU and tuning defaults, merges CPU ISA masks while preserving explicit options, rejects or disables incompatible feature combinations, enables implied ISA-level masks, handles long-double and float128 defaults, enables prefixed/PC-relative/MMA/fusion features where valid, applies subtarget override macros, configures scheduler and stack-protector options, updates initial global hooks and ABI settings, selects `rs6000_cost`, sets global GCC params, parses `-mrecip=`, validates ROP protection requirements, initializes register tables, saves the default target-option node, and finalizes link-stack/speculation settings.

Vectorizer control flows through simple target hooks plus the `rs6000_cost_data` class. Per-statement costs start with `rs6000_builtin_vectorization_cost`, receive small statement-specific adjustments, and are accumulated with frequency scaling. Loop finalization adds length-control shift costs, density penalties for high vector instruction density or many scalar-load vector constructors, discourages trivial versioned copy loops, and computes a suggested power-of-two unroll factor from reduction pressure, gather-load use, issue width, unroll limits, and estimated iteration counts.

Vectorized math builtin selection first checks exact VSX/AltiVec builtin matches for `copysign`, `ceil`, `floor`, `fma`, `trunc`, `nearbyint`, and `rint`. If no direct builtin applies, `rs6000_veclib_handler` may synthesize external libmass calls for supported unary and binary math functions under unsafe math and VSX.

Assembly startup emits verbose option comments, ELF `.machine` directives based on CPU/ISA flags, optional AltiVec `.machine`, and ELFv2 `.abiversion 2`.

Constant/vector expansion control includes several tiers: estimate scalar constants for costing, recognize AltiVec/VSX immediate vector constants, output direct assembly templates for easy vector constants, construct vectors by zeroing/splatting/constant-pool loads/direct moves/pack sequences/stack temporaries, implement fixed and variable vector element insertion, and split variable vector extraction either into scalar element loads from memory or VSX/AltiVec permute/shift/direct extract sequences.

## Dependencies

This chunk depends heavily on GCC backend infrastructure: RTL (`rtx`, `rtx_insn`, `machine_mode`), tree and gimple types, target hook tables, optabs, DF/CFG/loop APIs, vectorizer cost APIs, diagnostics, and generated instruction codes/predicates.

RS/6000-specific dependencies include target macros and enums from headers and generated files: `TARGET_*`, `OPTION_MASK_*`, `PROCESSOR_*`, `ABI_*`, `CMODEL_*`, `FIRST_*_REGNO`, register predicates, mode predicates, reciprocal masks, ISA mask groups, `rs6000-cpus.def`, `rs6000-internal.h`, `tm-constrs.h`, and generated `CODE_FOR_*` insn codes.

Several functions call helpers declared in this chunk but implemented later or elsewhere, including address legitimacy/reload helpers, builtin initialization/expansion/folding, ABI argument handling, stack/prologue/epilogue helpers, cost hooks, vector permutation helpers, `rs6000_emit_set_long_const`, `rs6000_stack_info`, `rs6000_force_indexed_or_indirect_mem`, `rs6000_allocate_stack_temp`, `rs6000_expand_extract_even`, `rs6000_expand_vector_set`, and `rs6000_is_valid_and_mask`.

Subtarget dependencies are conditional and significant: Mach-O/Darwin, XCOFF/AIX, ELF/Linux64, TLS assembler support, GNU attributes, PC-relative OS support, OSes missing AltiVec or PowerPC64 save/restore, and glibc version checks for IEEE 128-bit long-double ABI changes.

## Risks And Edge Cases

`rs6000_option_override_internal` is high-risk because option ordering matters. Comments explicitly warn that some VSX/AltiVec disabling must occur after implied ISA-mask expansion, PC-relative code-model checks must wait until after subtarget override macros, and PowerPC64 handling has legacy compatibility hacks. Moving checks can silently change target defaults or explicit-option diagnostics.

The hard-register tables are feature-dependent caches. Any new mode, register class, ISA feature, or reload pattern must update both the mode validity logic and `reg_addr` setup; otherwise later hooks can disagree about whether a mode is legal in a register or memory form.

Vector and float128 behavior crosses ABI boundaries. Long-double default changes may trigger psABI warnings, target attributes are forbidden from changing long-double size and some vector ABI settings, and float128 hardware/keyword support requires VSX, ISA 3.0, and 64-bit support in different combinations.

Addressing masks encode subtle architectural restrictions: update forms are disabled for some VSX scalar/vector cases, small integers in VSX can be indexed-only, DQ-form offsets require alignment, MMA vector pair/quad modes have even/divisible register requirements, and PC-relative/prefixed addresses alter what is considered legitimate.

The vector cost model contains heuristic constants and processor-specific assumptions. It can over- or under-estimate profitability for gather loads, strided/elementwise scalar-load vector construction, partial vectors before Power10, and unaligned VSX accesses.

Vector constant and element expansion code is endian-sensitive and mode-sensitive. Many paths assume exact vector widths, valid subregs, hard-register classes, ability to create pseudos, and specific ISA levels. Incorrect mode acceptance can lead to `gcc_unreachable`, wrong lane ordering, or invalid generated RTL.

The assembly `.machine` selection masks off some flags intentionally and falls back by ISA group. New ISA masks must be classified carefully, or the assembler may receive too weak or too strong a machine directive.

The chunk ends before `quad_load_store_p` finishes, so any conclusion about quad move recognition is incomplete from this chunk alone.

## Unresolved Cross-Chunk References

The rest of `quad_load_store_p` is outside this chunk. Its return behavior for the store case, fallback case, and any debug behavior cannot be fully determined here.

Most hook targets assigned in the large `TARGET_*` block are declared or referenced here but implemented later in `rs6000.cc` or in sibling RS/6000 files. Examples include address legitimacy, reload, ABI argument passing, builtins, prologue/epilogue, trampoline, constant-pool/TOC handling, and instruction costing.

Generated instruction patterns and predicates referenced through `CODE_FOR_*`, `gen_*`, and operand predicates are defined in machine description files and generated headers outside this chunk. The report can identify when those patterns are selected but not their exact RTL templates.

Subtarget override macro bodies and platform constants are outside this chunk. Darwin, AIX/XCOFF, ELF/Linux64, FreeBSD/Linux defaults, TLS, GNU attribute, and PC-relative OS support all need their headers/config fragments to resolve final behavior for a configured compiler.

Later chunks must cover remaining vector, address, ABI, scheduling, builtin, TOC, prologue/epilogue, and assembly-output implementations to connect the state initialized here to final code generation behavior.
