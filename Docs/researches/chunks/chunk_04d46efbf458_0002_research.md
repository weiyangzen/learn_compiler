# Chunk Research: chunk_04d46efbf458_0002

Source path: `sources/gcc/gcc/target.def`
Line range: 5702-7695

## Scope

This chunk covers the final visible tail of the `calls` hook vector, then a large portion of the top-level `TARGET_` hook namespace, followed by nested hook vectors for C front-end hooks, C++ front-end hooks, emulated TLS, target option hooks, shrink wrapping, mode switching, and memory tagging. It ends by generating target instruction hooks from `target-insns.def` and closing the `struct gcc_target` definition.

The file is declarative rather than executable in the usual sense. Its `DEFHOOK`, `DEFHOOKPOD`, `HOOK_VECTOR`, and `HOOK_VECTOR_END` macros define the API fields, documentation, signatures, and default implementations used to generate target hook declarations, initializers, and documentation for GCC back ends.

## APIs Defined In This Chunk

### Tail of `TARGET_CALLS_` / `calls` vector

- Lines 5702-5703 are the trailing signature/default for a hook that began before this chunk. The visible parameters are `(tree fundecl, tree funtype, poly_int64 size)` and the default is `default_return_pops_args`.
- `get_raw_result_mode(regno)` and `get_raw_arg_mode(regno)` select raw register modes for `__builtin_return` and `__builtin_apply_args`; both default to `default_get_reg_raw_mode`.
- `empty_record_p(type)` identifies ABI-empty records; default is false.
- `warn_parameter_passing_abi(ca, type)` lets a target warn about changed empty-class parameter passing ABI.
- `HOOK_VECTOR_END (calls)` closes the calls-specific hook vector at line 5743.

### Top-level target hooks after `calls`

- PIC hooks: `use_pseudo_pic_reg()` and `init_pic_reg()` control pseudo creation and initialization for `pic_offset_table_rtx`.
- Front-end semantic hooks: `invalid_conversion`, `invalid_unary_op`, `invalid_binary_op`, `promoted_type`, `convert_to_type`, and `verify_type_context` allow target-specific type validity, diagnostics, promotions, and conversions.
- Register mode and allocation hooks: `can_change_mode_class`, `ira_change_pseudo_allocno_class`, `lra_p`, `register_priority`, `register_usage_leveling_p`, `different_addr_displacement_p`, `spill_class`, `additional_allocno_class_p`, `compute_pressure_classes`, `class_likely_spilled_p`, `class_max_nregs`, `preferred_rename_class`, `cannot_substitute_mem_equiv_p`, `hard_regno_nregs`, `hard_regno_mode_ok`, `modes_tieable_p`, `hard_regno_scratch_ok`, and `hard_regno_call_part_clobbered`.
- Reload hooks: `secondary_reload`, `secondary_memory_needed`, `secondary_memory_needed_mode`, `preferred_reload_class`, and `preferred_output_reload_class` define how the compiler moves values among register classes and memory during reload/LRA.
- RTL expansion and addressing hooks: `cstore_mode`, `member_type_forces_blk`, `expand_divmod_libfunc`, `legitimize_address_displacement`, `expand_to_rtl_hook`, and `instantiate_decls`.
- ABI, frame, and register-use hooks: `get_multilib_abi_name`, `case_values_threshold`, `starting_frame_offset`, `compute_frame_layout`, `frame_pointer_required`, `can_eliminate`, `conditional_register_usage`, `stack_clash_protection_alloca_probe_range`, `extra_live_on_entry`, `call_fusage_contains_non_callee_clobbers`, `set_up_by_prologue`, and `warn_func_return`.
- Debug, compare, arithmetic, and atomic hooks: `avoid_store_forwarding_p`, `debug_unwind_info`, `reset_location_view`, `canonicalize_comparison`, `min_arithmetic_precision`, `atomic_test_and_set_trueval`, `atomic_align_for_mode`, and `atomic_assign_expand_fenv`.
- Boolean capability/data fields kept near the end of the top-level structure: `have_switchable_bss_sections`, `have_ctors_dtors`, `dtors_from_cxa_atexit`, `have_tls`, `have_srodata_section`, `terminate_dw2_eh_frame_info`, `asm_file_start_app_off`, `asm_file_start_file_directive`, `arm_eabi_unwinder`, `want_debug_pub_sections`, `delay_sched2`, `delay_vartrack`, and `no_register_allocation`.
- Final capability/data hooks: `run_target_selftests`, `have_shadow_call_stack`, `have_libatomic`, and `documentation_name`.

### `TARGET_C_` / `c` vector

This vector begins at lines 6561-6564 and ends at line 6625.

- `mode_for_suffix(c)` is undocumented and maps non-standard literal suffixes to machine modes.
- `excess_precision(type)` returns the C-family excess precision policy, using the same broad meaning as C99 `FLT_EVAL_METHOD`.
- `bitint_type_info(n, info)` reports support and ABI representation details for `_BitInt(N)`.
- `mode_for_floating_type(ti)` maps C `float`, `double`, and `long double` tree indexes to machine modes.

### `TARGET_CXX_` / `cxx` vector

This vector begins at lines 6628-6630 and ends at line 6789.

- C++ ABI construction hooks: `guard_type`, `guard_mask_bit`, `get_cookie_size`, and `cookie_has_size` define guard variable and array cookie ABI details.
- Visibility and linkage hooks: `import_export_class`, `determine_class_data_visibility`, `class_data_always_comdat`, `library_rtti_comdat`, `adjust_class_at_definition`, and `decl_mangling_context`.
- Constructor/destructor and key method ABI hooks: `cdtor_returns_this`, `key_method_may_be_inline`, `use_aeabi_atexit`, `use_atexit_for_cxa_atexit`, and `adjust_cdtor_callabi_fntype`.

### `TARGET_EMUTLS_` / `emutls` vector

This vector begins at lines 6791-6794 and ends at line 6878.

- Helper names: `get_address` and `register_common` default to libgcc emulated TLS builtins.
- Section and naming fields: `var_section`, `tmpl_section`, `var_prefix`, and `tmpl_prefix`.
- Object layout and initialization: `var_fields(type, name)` and `var_init(var, decl, tmpl_addr)`.
- Behavior flags: `var_align_fixed` and `debug_form_tls_address`.

### `TARGET_OPTION_` / `target_option_hooks` vector

This vector begins at lines 6880-6882 and ends at line 7080, although lines 7025-7028 temporarily reset `HOOK_PREFIX` to `TARGET_` before defining inlining-related hooks inside the same vector.

- Attribute parsing hooks: `valid_attribute_p` for `attribute((target("...")))` and `valid_version_attribute_p` for `attribute((target_version("...")))`.
- Option persistence hooks: `save`, `restore`, `post_stream_in`, and `print` handle target-specific fields in `cl_target_option`, `gcc_options`, and LTO-streamed option data.
- Pragma and override hooks: `pragma_parse` handles `#pragma GCC target`, and `override` handles target command-line option fixups after parsing.
- Function multiversioning hooks: `same_function_versions` and `functions_b_resolvable_from_a`.
- Inlining and per-function target info hooks: `can_inline_p`, `update_ipa_fn_target_info`, `need_ipa_fn_target_info`, and `relayout_function`.

### `TARGET_SHRINK_WRAP_` / `shrink_wrap` vector

This vector begins at lines 7131-7133 and ends at line 7184.

- `get_separate_components()` discovers separately shrink-wrappable components.
- `components_for_bb(bb)` marks components needed before or after a basic block.
- `disqualify_components(components, e, edge_components, is_prologue)` clears unsupported components for a CFG edge.
- `emit_prologue_components` and `emit_epilogue_components` emit selected component insns.
- `set_handled_components` tells normal prologue/epilogue patterns to skip components already emitted by shrink wrapping.

### `TARGET_MODE_` / `mode_switching` vector

This vector begins at lines 7431-7434 and ends at line 7558.

- `emit(entity, mode, prev_mode, regs_live)` emits mode-switching insns.
- `needed(entity, insn, regs_live)` reports the mode required before an insn.
- `after(entity, mode, insn, regs_live)` reports the entity mode after an insn.
- `confluence(entity, mode1, mode2)` merges incoming modes at CFG joins.
- `backprop(entity, mode1, mode2)` propagates downstream mode needs backward through blocks without their own requirements.
- `entry(entity)`, `exit(entity)`, and `eh_handler(entity)` describe guaranteed or required modes at function entry, return, and exception handler entry.
- `priority(entity, n)` defines processing order for modes of an entity.

### `TARGET_MEMTAG_` / `memtag` vector

This vector begins at lines 7560-7562 and ends at line 7643.

- Capability and sizing hooks: `can_tag_addresses()`, `tag_bitsize()`, and `granule_size()`.
- Tag creation and address manipulation hooks: `insert_random_tag`, `add_tag`, `set_tag`, `extract_tag`, and `untagged_pointer`.
- These hooks support hardware-assisted address tagging for uses such as `-fsanitize=hwaddress` and memtag stack sanitizer.

### Generated target-insn hooks

Lines 7647-7660 repeatedly define `DEF_TARGET_INSN(NAME, PROTO)` and include `target-insns.def` to generate three APIs per target instruction:

- `have_NAME()` boolean availability hooks.
- `gen_NAME(...)` RTL instruction generator hooks returning `rtx_insn *`.
- `code_for_NAME` POD fields storing `enum insn_code` values, defaulting to `CODE_FOR_nothing`.

## Control Flow

There is no direct runtime control flow in this chunk. The control flow is macro-expansion flow:

- `HOOK_PREFIX` is redefined to change generated names and struct nesting for hook groups.
- `HOOK_VECTOR` opens a substructure or named hook group.
- `DEFHOOK` records a function hook, its documentation, return type, parameter list, and default implementation.
- `DEFHOOKPOD` records a plain data field with documentation, type, and default value.
- `HOOK_VECTOR_END` closes the current group.
- The `target-insns.def` include is intentionally processed three times under different macro definitions to generate availability, generator, and instruction-code hook surfaces.

Downstream compiler control flow depends heavily on the default hook values chosen here. For example, register allocation will call hooks such as `hard_regno_mode_ok`, `class_max_nregs`, and `can_change_mode_class`; C/C++ front ends call type, excess precision, guard, and ABI hooks; target option parsing calls the `target_option_hooks` vector; mode switching and shrink wrapping pass logic relies on the corresponding hook vectors.

## State And Data Effects

Most hooks are pure queries by convention, but several are explicitly stateful or mutating:

- `init_pic_reg` initializes `pic_offset_table_rtx`.
- `warn_parameter_passing_abi`, `verify_type_context`, and `same_function_versions` may emit diagnostics.
- `secondary_reload` writes details into `secondary_reload_info`, including `icode` and `extra_cost`.
- `compute_pressure_classes` fills an output array.
- `legitimize_address_displacement` writes `offset1` and `offset2`.
- `conditional_register_usage` may modify global register state: `fixed_regs`, `call_used_regs`, `global_regs`, `reg_names`, and `reg_class_contents`.
- `valid_attribute_p` and `valid_version_attribute_p` should update `DECL_FUNCTION_SPECIFIC_TARGET`.
- `save`, `restore`, `post_stream_in`, and `print` manage persisted target option state.
- `update_ipa_fn_target_info` and `need_ipa_fn_target_info` mutate an `unsigned int&` target-info accumulator.
- `extra_live_on_entry`, `set_up_by_prologue`, and shrink-wrap hooks mutate bitmaps or hard register sets.
- `atomic_assign_expand_fenv` writes expression trees through `hold`, `clear`, and `update`.
- Emulated TLS hooks generate field lists and initializer constructors for TLS control objects.

The POD fields define target capability or configuration state inside `gcc_target` rather than call behavior. Defaults in this chunk are conservative: most optional features are false or `NULL`; many query hooks return identity, false, true, or target-independent defaults.

## Dependencies

This chunk depends on GCC's target hook macro framework, especially `DEFHOOK`, `DEFHOOK_UNDOC`, `DEFHOOKPOD`, `HOOK_VECTOR`, `HOOK_VECTOR_END`, and `HOOK_PREFIX`. Their definitions are outside the requested range.

The hook signatures reference many GCC internal types and globals, including:

- Tree and front-end types: `tree`, `const_tree`, `location_t`, `type_context_kind`, `enum tree_index`, `enum excess_precision_type`, `enum flt_eval_method`, and `struct bitint_info`.
- RTL and register allocation types: `rtx`, `rtx_insn`, `machine_mode`, `fixed_size_mode`, `scalar_int_mode`, `reg_class_t`, `enum reg_class`, `secondary_reload_info`, `HARD_REG_SET`, `hard_reg_set_container`, `sbitmap`, `bitmap`, `basic_block`, and `edge`.
- Option and LTO types: `struct cl_target_option`, `struct gcc_options`, `FILE`, `string_slice`, and `gimple`.
- Constants and macros referenced in documentation or defaults: `VOIDmode`, `BLKmode`, `Pmode`, `ptr_mode`, `CODE_FOR_nothing`, `CALL_REALLY_USED_REGISTERS`, `FRAME_POINTER_REGNUM`, `ARG_POINTER_REGNUM`, `PIC_OFFSET_TABLE_REGNUM`, `OPTIMIZE_MODE_SWITCHING`, and `NUM_MODES_FOR_MODE_SWITCHING`.
- Default implementations such as `default_get_reg_raw_mode`, `default_secondary_reload`, `default_class_max_nregs`, `default_target_option_valid_attribute_p`, `default_target_can_inline_p`, and many `hook_*` helper defaults.
- The external include `target-insns.def`, whose content determines the generated `have_*`, `gen_*`, and `code_for_*` hook names.

## Risks And Invariants

- The chunk begins inside a hook declaration. Any generated API review must resolve the preceding lines to identify the hook name and documentation for the visible `(tree fundecl, tree funtype, poly_int64 size)` signature and `default_return_pops_args` default.
- Several hooks have implicit pair or group invariants. For shrink wrapping, if `get_separate_components` is defined, the other hooks in that group must also be defined. For mode switching, `entry` and `exit` are documented as requiring each other when either is defined.
- Register allocation hooks are tightly coupled. Incorrect combinations of `hard_regno_mode_ok`, `hard_regno_nregs`, `modes_tieable_p`, `can_change_mode_class`, reload hooks, and register classes can create wrong-code risks or reload/LRA failures.
- `secondary_reload` is especially sensitive because it coordinates intermediate registers, scratch registers, md patterns, and copy costs. The documentation notes unsupported scratch memory operands and interaction with `TARGET_SECONDARY_MEMORY_NEEDED`.
- `conditional_register_usage` can mutate global register availability after command-line register options have been applied. A backend must also keep constraints consistent, especially when disabling whole register classes.
- `stack_clash_protection_alloca_probe_range` documents an ABI-sensitive outgoing-argument requirement; using a nonzero range without satisfying the outgoing-argument condition can corrupt the stack.
- Target option hooks affect function-specific options, pragma state, LTO streaming, function multiversioning, and inlining. A mismatch among validation, save/restore, same-version checks, and `can_inline_p` can cause invalid cross-version inlining or lost option state.
- Some hooks intentionally emit diagnostics while others must be silent or query-only. Misusing diagnostic hooks in silent contexts can produce duplicate or premature errors.
- `target-insns.def` inclusion relies on macro hygiene. The chunk correctly undefines `DEF_TARGET_INSN` after each include; any added local macro state here would affect generated hook fields.
- Boolean fields are deliberately grouped near the end. The comment "Leave the boolean fields at the end" suggests layout or generated-code expectations elsewhere; moving fields could have ABI or initialization consequences inside GCC's generated target structures.

## Unresolved Cross-Chunk References

- The hook declaration ending at lines 5702-5703 starts before this chunk. The hook name and complete documentation are outside the requested range.
- The definitions of the target hook macros and generated `struct gcc_target` scaffolding are outside this range, so exact generated C/C++ syntax must be confirmed in the macro-definition chunk.
- Many default implementations named here are declared or defined elsewhere. This chunk documents which defaults are selected but not their behavior beyond the embedded documentation.
- The consumers of these hooks are outside this range: front ends, register allocation, reload/LRA, stack clash protection, IPA inlining, shrink wrapping, mode switching, memtag sanitizers, TLS lowering, debugging/unwind emission, and atomic expansion.
- `target-insns.def` is included but not shown in this chunk. The concrete list of generated instruction hooks is therefore unresolved here.
- The file closes `struct gcc_target` at line 7694; any following generated declarations, sanity checks, or macro undefinitions are outside this chunk.
