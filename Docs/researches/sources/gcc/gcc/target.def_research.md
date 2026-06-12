# Research: sources/gcc/gcc/target.def

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_497a23094d88_0001: lines 1-5701
- chunk_04d46efbf458_0002: lines 5702-7695

## Synthesized Findings

### chunk_497a23094d88_0001 lines 1-5701

# Chunk Research: chunk_497a23094d88_0001

Source path: `sources/gcc/gcc/target.def`
Line range: 1-5701

## Scope

This chunk is the first 5,701 lines of GCC's target hook definition file. It is not ordinary executable C++ code; it is macro-driven declaration input consumed by files that define `DEFHOOK`, `DEFHOOKPOD`, `DEFHOOK_UNDOC`, `HOOK_VECTOR`, and related macros. The chunk starts with the target hook file preamble and the include of `target-hooks-macros.h`, then defines the root `gcc_target` initializer and several nested hook vectors. The requested range ends in the documentation string for `TARGET_RETURN_POPS_ARGS`, before that hook's visible signature/default and before the `TARGET_CALLS` vector is closed.

## APIs and Hook Groups

- Lines 22-33 establish the macro contract and begin the root target hook vector: includers must provide the hook-generation macros, `HOOK_TYPE` is set to `"Target Hook"`, and `HOOK_VECTOR (TARGET_INITIALIZER, gcc_target)` starts the top-level target structure.
- Lines 31-929 define the `TARGET_ASM_OUT` / `asm_out` hook vector. Visible hooks cover assembler expression syntax, integer emission, CFI/unwind and exception labels, symbol visibility, function prologue/epilogue text emission, sections and relocations, constructor/destructor emission, C++ MI thunk emission, file/LTO boundaries, command-line switch recording, section anchors, debug filename output, constant address printing, operand printing, and assembler-name mangling.
- Lines 935-1620 define the `TARGET_SCHED` / `sched` vector. Hooks expose scheduler costs, priorities, issue rates, ready-list reordering, macro fusion, DFA cycle state, multipass scheduling callbacks, costly-dependence decisions, speculation support, scheduler context save/restore, dispatch scheduling, exposed-pipeline state, reassociation width, and scheduling-fusion priorities.
- Lines 1625-1653 define `TARGET_SIMD_CLONE` hooks for OpenMP SIMD clone vector sizes, target attributes, and clone usability.
- Lines 1658-1665 define the `TARGET_SIMT` vector with a visible hook for SIMT thread-group vectorization factor.
- Lines 1670-1680 define the `TARGET_OMP` vector with OpenMP device trait matching for kind/arch/ISA.
- Lines 1685-1783 define the `TARGET_GOACC` vector. Hooks validate OpenACC launch dimensions, report dimension limits, lower fork/join and reduction operations, adjust or expand accelerator-private variables, create worker broadcast records, and lay out shared memory.
- Lines 1788-2116 define the `TARGET_VECTORIZE` vector. Hooks provide vector builtin lookup, vectorization costs, preferred vector alignments and modes, vector permutation support, misalignment support, reduction splitting, alternate autovectorization modes, vector mask modes, masked-operation cost policy, gather/scatter preferences and builtins, and vector cost-model allocation.
- Lines 2121-3443 return to top-level `TARGET_` hooks for conditional internal-function defaults, instruction selection, offload symbol recording, absolute alignment, option updates, libgcc modes, attribute merging and compatibility, bit-field layout, endian queries, scalar/fixed/decimal floating support, builtins, function multiversioning, mangling, libfuncs/libc/libm policy, jump modification, conditional compare support, constants, TLS, address legitimacy, section anchors, IFUNC support, sibling calls, current-function context, symbol binding, profiling, section info encoding, shift/truncation behavior, setjmp behavior, pointer modes, errno aliasing, mode bit-transfer capability, and red-zone asm clobbers.
- Lines 3445-3589 define `TARGET_ADDR_SPACE_HOOKS` for named address spaces: pointer and address modes, valid pointer modes, address legitimacy and legalization, subset relationships, whether address zero is valid, RTL conversion between spaces, DWARF encoding, diagnostics, and alternate address spaces for compiler-generated read-only data.
- Lines 3594-4890 continue top-level hooks for local alignment lowering, static and constant alignment, mode-attribute translation, scalar/vector mode support, vector ABI compatibility and alignment, array modes, libgcc floating-mode support, `_FloatN` support, register and memory move costs, callee-save and frame allocation costs, by-pieces memory operation policy, unaligned access cost, optab availability, small register classes, flags register number, RTL and address costs, instruction and if-conversion costs, poly-int estimates, delay-slot speculation policy, initial-value allocation, UNSPEC trap analysis, DWARF register/CFI support, fixed condition-code registers, late prologue/epilogue policy, target reorg, `va_list` and PCH hooks, short enums, setjmp frame values, inline asm adjustment, stack protector support, stack scrubbing support, speculation-safe value support, low-overhead loop hooks, combined-insn validation, DLL import validation, constant anchors, memory model checking, and AddressSanitizer shadow policy.
- Lines 4891-5701 start `TARGET_CALLS` / `calls`, whose members have no special macro prefix. Visible call hooks cover promotion, struct returns, pass-by-reference, varargs setup, call argument staging, argument naming, stack/register passing policy, argument advancement and padding, function return locations, libcall results, ABI descriptors, stack-boundary and DRAP handling, zeroing call-used registers, debug stack slots for arguments, static chains, trampolines, custom nested-function descriptors, and the opening documentation for callee/caller argument popping.

## Control Flow

The source's control flow is expansion-time rather than runtime flow. `HOOK_VECTOR` opens a logical struct/vector scope, individual `DEFHOOK*` entries add typed fields with documentation and defaults, `HOOK_VECTOR_END` closes complete vectors, and `#undef`/`#define HOOK_PREFIX` changes the generated hook names between groups. The visible sequence is linear and declarative; any real runtime dispatch happens later through generated `targetm` fields and backend overrides, not inside this file.

Within the declared APIs, there are important behavioral call sequences:

- Assembler output hooks are invoked by assembly emission paths around object emission, function boundaries, section switches, labels, unwind metadata, symbol visibility, file start/end, and operand printing.
- Scheduler hooks are invoked by Haifa/DFA scheduling before, during, and after scheduling regions and cycles; several callbacks are paired (`init`/`finish`, `init_global`/`finish_global`, context allocation/init/set/clear/free, multipass begin/issue/backtrack/end/init/fini).
- OpenACC/OpenMP/SIMD/SIMT hooks participate in front-end and middle-end lowering decisions before RTL expansion.
- Vectorization hooks feed cost and legality decisions in the tree vectorizer and decide whether vector builtins, masks, gathers/scatters, permutations, misaligned operations, and alternate vector modes are available.
- Address and constant hooks are queried by RTL expansion, reload/LRA, CSE, section selection, and address validation. Several hooks distinguish strict reload-time addressing from non-strict pre-reload addressing.
- Calls hooks form an ABI protocol: argument promotion and classification feed `TARGET_FUNCTION_ARG`, `TARGET_FUNCTION_ARG_ADVANCE` updates cumulative state, call setup hooks bracket argument emission, return-value hooks define caller/callee result locations, and trampoline/static-chain hooks support nested functions.

## State

This chunk defines hook metadata and default initializers rather than local mutable variables. The state it exposes is target state stored in generated target hook structures, especially:

- The top-level `gcc_target` structure and nested structs such as `asm_out`, `sched`, `simd_clone`, `simt`, `omp`, `goacc`, `vectorize`, `addr_space`, and `calls`.
- Hook defaults, including function defaults such as `default_assemble_integer`, `default_function_section`, `default_vectorize_create_costs`, `default_legitimate_address_p`, `default_function_arg`, and many `hook_*` no-op/constant helpers.
- POD default values such as assembler directive strings, `TARGET_ASM_UNWIND_EMIT_BEFORE_INSN` defaulting true, `.GCC.command.line`, `.rodata`, `absolute_biggest_alignment`, `libfunc_gnu_prefix`, anchor offsets, `flags_regnum`, low-overhead-loop costs, and `custom_function_descriptors`.
- Implicit compiler-global state referenced by hook documentation, including `flag_pic`, `regs_ever_live`, `frame_pointer_needed`, `current_function_is_leaf`, `crtl->args.pops_args`, `cfun`, reload state, target flags, section flags, register classes, `Pmode`, `ptr_mode`, `word_mode`, and machine modes.

The file itself relies on macro expansion state through `HOOK_PREFIX`. That prefix changes from `TARGET_ASM_` to `TARGET_`, then to group-specific prefixes such as `TARGET_SCHED_`, `TARGET_VECTORIZE_`, `TARGET_ADDR_SPACE_`, and no special prefix for `TARGET_CALLS`. Mis-scoping a prefix would generate or initialize the wrong hook names.

## Dependencies

- `target-hooks-macros.h` is included at line 24 and defines or supports the macro language used here.
- Includers of `target.def` must provide the expansion macros. The same file can be included multiple times to generate declarations, initializers, documentation, or other hook tables.
- Type dependencies visible in signatures include GCC core IR and backend types: `tree`, `const_tree`, `rtx`, `const_rtx`, `rtx_insn`, `rtx_call_insn`, `machine_mode`, `scalar_mode`, `scalar_int_mode`, `scalar_float_mode`, `opt_machine_mode`, `section`, `function`, `gimple_stmt_iterator`, `gcall`, `edge`, `HARD_REG_SET`, `addr_space_t`, `cumulative_args_t`, `function_arg_info`, `predefined_function_abi`, `poly_int64`, `poly_uint64`, `wide_int`/`widest_int`, and DWARF CFI types.
- Default implementations and helper defaults are external to this file, mostly named `default_*` or `hook_*`. The chunk references these extensively but does not define them.
- Documentation strings reference many GCC subsystems that consume hooks: `varasm.cc`, `haifa-sched.cc`, `optabs.cc`, `tree-switch-conversion.cc`, `gimple-crc-optimization.cc`, `gimplify.cc`, DWARF/unwind generation, OpenMP/OpenACC lowering, vectorizers, reload/LRA, CSE, register allocation, PCH, libgcc, sanitizer lowering, and call expansion.
- Many hooks preserve compatibility with older target macros or machine-description patterns, such as `GLOBAL_ASM_OP`, `ASM_GENERATE_INTERNAL_LABEL`, `PRINT_OPERAND`, `PRINT_OPERAND_ADDRESS`, `PROMOTE_MODE`, `FUNCTION_VALUE`, `LIBCALL_VALUE`, `FUNCTION_VALUE_REGNO_P`, `STATIC_CHAIN_REGNUM`, `PUSH_ROUNDING`, `REG_PARM_STACK_SPACE`, `TRAMPOLINE_SIZE`, `CLEAR_CACHE_INSN`, `STRICT_ALIGNMENT`, `SHIFT_COUNT_TRUNCATED`, and named RTL patterns.

## Risks and Edge Cases

- This file is a macro DSL. Syntax errors, argument ordering mistakes, or unbalanced `HOOK_VECTOR` scopes can break all generated target hook declarations and initializers, often far from the edited line.
- The line range ends mid-definition for `TARGET_RETURN_POPS_ARGS`; a chunk-level consumer must not assume the hook is complete from this report alone.
- Documentation and signatures are tightly coupled. In several places comments mention legacy macros or document old interfaces; changing hook signatures without updating generated documentation would create backend migration risk.
- Many defaults are permissive no-ops or conservative fallbacks. A backend that fails to override required hooks may silently get poor code generation, ABI-incompatible calls, missing unwind metadata, disabled vectorization, or unavailable sanitizer/runtime support.
- Call ABI hooks are especially sensitive: inconsistent answers between promotion, `function_arg`, `function_incoming_arg`, return-value hooks, varargs hooks, stack alignment hooks, and `return_pops_args` can create caller/callee ABI mismatches.
- Scheduler hooks often form paired lifecycle protocols. Backends that allocate target scheduler context in `init`, multipass hooks, or context hooks must also release or restore it consistently.
- Address-legitimacy hooks distinguish strict and non-strict variants. Accepting pseudo-registers or symbolic addresses in the wrong phase can cause reload/LRA failures or invalid assembly output.
- Vector and mode hooks influence both type layout and optimization legality. Returning true for modes or vector operations that are only partially supported can expose invalid RTL patterns later in expansion.
- POD defaults such as `custom_function_descriptors`, `flags_regnum`, section prefixes, and low-overhead-loop costs encode sentinel meanings. Misinterpreting these values can alter ABI, generated debug info, optimization heuristics, or nested-function security properties.
- Some hooks allow target-specific diagnostics or user-visible warnings. Defaults that suppress diagnostics may be correct for generic targets but inadequate for targets whose features depend on command-line options.

## Unresolved Cross-Chunk References

- The `TARGET_CALLS` vector starts at line 4893 and is still open at line 5701. Its remaining hooks, `HOOK_VECTOR_END (calls)`, and subsequent top-level vectors or hooks are outside this chunk.
- `return_pops_args` begins at line 5665, but the requested range ends inside its documentation string at line 5701. Its type, parameter list, default implementation, and closing macro syntax are outside the visible range.
- All default functions and helper hooks referenced here, such as `default_*`, `hook_*`, `targhook_*`, and `std_*`, are declarations by reference only from this chunk's perspective.
- The macro definitions in `target-hooks-macros.h` and the includers that expand `target.def` are outside this chunk, so the exact generated C++ declarations and initializer syntax must be resolved during per-file merge or surrounding-file research.
- Backend overrides that define target-specific behavior are not present in this file. This chunk only defines the hook surface and defaults, not any architecture-specific implementation.


### chunk_04d46efbf458_0002 lines 5702-7695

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

