# Chunk Research: chunk_08e13c2e0c24_0003

Source path: `sources/gcc/gcc/config/rs6000/rs6000.cc`
Line range: 17398-26646

## Scope

This chunk covers a large middle section of the PowerPC/RS6000 GCC backend. It starts inside TOC constant hashing support, then defines assembly-output helpers, function profiling emission, scheduler hooks and dispatch-group modeling, trampoline setup, attributes, ABI-specific ELF/XCOFF/Darwin section and symbol emission, RTL and instruction cost hooks, vector and reciprocal expansion helpers, return-value/register-pressure hooks, mode support hooks, target attribute and pragma parsing, function multiversioning dispatch generation, IPA target-info hooks, call expansion for AIX/ELFv2/SysV/Darwin, and the start of address-form classification for prefixed/non-prefixed instructions.

The chunk is hook-heavy: many functions are target hook implementations or helpers used by machine descriptions and other backend callbacks. Platform-specific code is guarded by `TARGET_ELF`, `TARGET_XCOFF`, `TARGET_MACHO`, `TARGET_AIX_OS`, `USING_ELFOS_H`, `HAVE_AS_TLS`, and related configure macros.

## APIs And Entry Points

Important externally visible or hook-facing functions in this chunk include:

- `toc_hasher::hash` and `toc_hasher::equal`: hash/equality support for TOC entry de-duplication.
- `rs6000_xcoff_strip_dollar`, `rs6000_output_symbol_ref`, `output_toc`, `output_ascii`, `rs6000_gen_section_name`, `output_profile_hook`, and `output_function_profiler`: assembly emission helpers for symbols, TOC entries, strings, unique XCOFF sections, and profiling.
- Scheduler hooks and helpers: `rs6000_variable_issue`, `rs6000_adjust_cost`, `rs6000_adjust_priority`, `rs6000_issue_rate`, `rs6000_use_sched_lookahead`, `rs6000_use_sched_lookahead_guard`, `rs6000_sched_reorder`, `rs6000_sched_reorder2`, `rs6000_sched_init`, `rs6000_sched_finish`, scheduling context allocation/save/restore/free, and `rs6000_sched_can_speculate_insn`.
- Trampoline and attribute hooks: `rs6000_trampoline_size`, `rs6000_trampoline_init`, `rs6000_attribute_takes_identifier_p`, `rs6000_handle_altivec_attribute`, `rs6000_mangle_type`, `rs6000_handle_longcall_attribute`, `rs6000_set_default_type_attributes`, `rs6000_longcall_ref`, `rs6000_handle_struct_attribute`, and `rs6000_ms_bitfield_layout_p`.
- ELF/Darwin/XCOFF hooks: `rs6000_elf_asm_init_sections`, `rs6000_elf_select_rtx_section`, `rs6000_elf_encode_section_info`, `rs6000_elf_in_small_data_p`, `rs6000_elf_reloc_rw_mask`, constructor/destructor output, `rs6000_elf_declare_function_name`, `rs6000_elf_file_end`, Darwin PIC/stub helpers, XCOFF section selection/output, function and object declaration, common output, DWARF-relative output, TLS section info encoding, and `rs6000_asm_weaken_decl`.
- Cost and allocation hooks: `rs6000_rtx_costs`, `rs6000_insn_cost`, `rs6000_register_move_cost`, `rs6000_memory_move_cost`, `rs6000_ira_change_pseudo_allocno_class`, `rs6000_compute_pressure_classes`, `rs6000_can_eliminate`, and `rs6000_initial_elimination_offset`.
- RTL expansion helpers: `rs6000_load_constant_and_splat`, `rs6000_emit_madd`, `rs6000_emit_nmsub`, `rs6000_emit_swdiv`, `rs6000_emit_swsqrt`, `rs6000_emit_popcount`, `rs6000_emit_parity`, AltiVec/VSX vector permute expansion, `rs6000_expand_extract_even`, `rs6000_expand_interleave`, and `rs6000_scale_v2df`.
- ABI value and mode hooks: `rs6000_function_value`, `rs6000_libcall_value`, `rs6000_debugger_regno`, `rs6000_eh_return_filter_mode`, `rs6000_translate_mode_attribute`, scalar/vector/libgcc mode support hooks, `_FloatN` and suffix mode selection, `invalid_arg_for_unprototyped_fn`, `rs6000_stack_protect_fail`, and `rs6000_asan_shadow_offset`.
- Function-specific target options and multiversioning: `rs6000_valid_attribute_p`, `rs6000_pragma_target_parse`, `rs6000_activate_target_options`, `rs6000_set_current_function`, save/restore/print hooks, `rs6000_disable_incompatible_switches`, `rs6000_clone_priority`, `rs6000_compare_version_priority`, `rs6000_get_function_versions_dispatcher`, resolver construction, dispatch-body generation, IPA target-info collection, and `rs6000_can_inline_p`.
- Call/address helpers near the end: `rs6000_allocate_stack_temp`, `rs6000_force_indexed_or_indirect_mem`, `rs6000_legitimate_constant_p`, AIX TLS precompute hook, `rs6000_call_aix`, `rs6000_sibcall_aix`, `rs6000_call_sysv`, `rs6000_sibcall_sysv`, Darwin call wrappers, `rs6000_fndecl_pcrel_p`, `rs6000_function_pcrel_p`, `rs6000_pcrel_p`, `address_to_insn_form`, and the beginning of `address_is_non_pfx_d_or_x`.

## Control Flow

TOC and symbol emission flows from constant classification to assembly text. `output_toc` first rejects TOC emission under no-TOC/PC-relative modes, de-duplicates non-label TOC entries through `toc_hash_table`, aligns large constants when required, emits internal labels, then specializes output by constant kind, ABI, pointer width, endian order, TLS model, vtable naming, and minimal/full TOC mode.

Profiling output is split by ABI. `output_profile_hook` emits RTL library calls for AIX/ELFv2/Darwin except kernel profiling. `output_function_profiler` writes inline assembly only for ABI_V4 and varies GOT/local-label setup by PIC mode, secure PLT, link stack, and profile counters.

The scheduler path maintains per-basic-block state and ready-list state. `rs6000_variable_issue_1` records the last scheduled instruction, handles group termination, cracked and microcoded instructions, and returns remaining issue slots. Cost adjustment is based on dependency type, instruction attributes, processor tuning, store/load address-generation relationships, dot forms, update forms, divide/multiply latency, and branch/compare separation. `rs6000_sched_reorder` runs at cycle boundaries and `rs6000_sched_reorder2` runs after each issue, dispatching to Power6 load/store pendulum logic, Power9 divide/vector pairing, or Power10/Power11 store-fusion pairing.

Dispatch-group repair after reload is handled by `rs6000_sched_finish`. It either pads scheduler-marked groups or recomputes processor-estimated groups with `redefine_groups`, using active-insn scanning, issue-rate simulation, costly-dependency checks, and optional nop insertion. Group boundaries are represented by using `TImode` on next instructions in this local scheduling convention.

Trampoline initialization branches by ABI. AIX builds a function descriptor directly in the trampoline memory and may reject nested-function addresses under `-mno-pointers-to-nested-functions`; ELFv2/Darwin/V4 call `__trampoline_setup`.

Attribute and target-option control flow is parse/override/restore oriented. `rs6000_handle_altivec_attribute` strips pointer/function/array layers, validates element types, maps scalar and existing vector modes to canonical AltiVec bool/pixel/vector type nodes, propagates qualifiers, and reconstructs the original type shape. `rs6000_inner_target_options` tokenizes target strings, handles `cpu=` and `tune=`, maps `no-` prefixes through mask and variable tables, applies VSX implications, and diagnoses invalid or disallowed options. The attribute and pragma hooks save current options, apply requested options through `rs6000_option_override_internal`, build target/optimization nodes, then restore prior global state.

ELF, XCOFF, and Darwin assembly paths each implement their platform's section and symbol rules. ELF code initializes TOC/sdata sections, selects TOC for special constant-pool entries, rewrites AIX ABI function symbol names on non-AIX ELF, emits function descriptors or local entry prologue metadata, writes GNU ABI attributes at file end, and emits constructor/destructor tables with relocatable fixups. XCOFF code creates compilation-unit-specific CSECT names, assigns mapping classes, handles aliases as labels because `.set` semantics are unsuitable, converts dollar signs when needed, emits function descriptors and dot-symbol function labels, and appends section mapping-class suffixes to eligible symbol refs.

Costing control flow is mostly classification-based. `rs6000_rtx_costs` returns complete costs for constants, memory, many integer operations, FP operations, comparisons, shifts, bit operations, divides/modulos, and special UNSPECs, while allowing recursive scanning where subexpression costs matter. `rs6000_insn_cost` uses explicit insn cost attributes, size cost, instruction length adjusted for prefixed instructions, number-of-insns attributes, and type-specific latency-like costs. Register and memory move costs favor same-class VSX/FPR/Altivec moves, direct moves when available, GPR moves, and spill paths through memory or GPRs.

Vector and math expansion helpers emit RTL sequences. Software divide uses Newton-Raphson reciprocal refinement, software sqrt/rsqrt uses Goldschmidt refinement, and both assume non-trapping finite operands. Popcount/parity choose hardware instructions when available and otherwise build byte-popcount plus multiply/shift or xor/shift reductions. Constant vector permutes are matched against splat, pack, merge, and `xxpermdi` patterns before falling back to AltiVec `vperm`; little-endian paths adjust selector numbering and sometimes swap operands.

Return-value hooks classify scalar, vector, complex, decimal, homogeneous aggregate, Darwin64 struct, and 32-bit PowerPC64 split returns into GPR/FPR/Altivec registers or `PARALLEL` return descriptions. Mode-support hooks explicitly handle TImode exclusion for 32-bit ABI, decimal floating support, IEEE/IBM 128-bit modes, unsupported IEEE128 vectors, `_FloatN` mapping, and long-double suffix behavior.

Function multiversioning starts from priority calculation over `target` attributes and ISA masks. Dispatcher lookup requires a default version and ifunc support. Resolver creation builds an artificial `void *` resolver with an ifunc attribute, then dispatch generation orders clone functions by descending ISA priority and adds basic-block conditions that call `__builtin_cpu_supports` before returning the selected function address.

Call expansion branches by ABI and direct/indirect/longcall form. AIX/ELFv2 calls may save and restore TOC, load function descriptors, prepare r12/CTR, load static chains, mark PLT sequences with UNSPECs, and record ABI registers as call uses. SysV calls similarly handle longcall PLT sequences, CTR setup, secure-PLT PIC uses, LR clobbers, and sibling-call returns. Darwin call expansion shares SysV-like indirect handling and can request compiler branch islands for older 32-bit symbol-stub cases.

The address-classification code at the end classifies addresses into base-register, indexed, update, PC-relative local/external, LO_SUM, D/DS/DQ, prefixed numeric, or bad forms. The visible part of `address_is_non_pfx_d_or_x` begins using that classifier to accept only non-prefixed D/DS/X/base forms.

## State And Invariants

Key mutable state in this chunk includes:

- TOC state: `toc_hash_table`, `toc_initialized`, TOC/minimal TOC section globals, TOC labels, and TLS-specific companion labels.
- Scheduler state: `cached_can_issue_more` from earlier code, plus `last_scheduled_insn`, `load_store_pendulum`, `divide_cnt`, and `vec_pairing`, all mirrored in `rs6000_sched_context`.
- ABI and assembly globals: `asm_out_file`, `in_section`, `main_input_filename`, Darwin `branch_islands`, XCOFF section-name globals, `xcoff_tls_exec_model_detected`, `need_toc_init`, `rs6000_pic_labelno`, and file-end flags such as `rs6000_passes_float`, `rs6000_passes_vector`, and `cpu_builtin_p`.
- Target option state: `rs6000_isa_flags`, `rs6000_isa_flags_explicit`, `rs6000_cpu_index`, `rs6000_tune_index`, `target_option_current_node`, `target_option_default_node`, `rs6000_previous_fndecl`, and saved target globals in target option nodes.
- Cost and register-allocation state: `rs6000_cost`, `dbg_cost_ctrl`, register class contents, hard-register numbering, and processor tuning through `rs6000_tune`.
- Function/call state: `cfun`, `crtl`, `global_tlsarg`, `CALL_INSN_FUNCTION_USAGE`, TOC save state in `cfun->machine`, and cgraph function-version metadata.

Important invariants include:

- `output_toc` assumes no TOC entry emission under `TARGET_NO_TOC_OR_PCREL` and requires supported symbolic bases after peeling `CONST + CONST_INT`.
- Scheduler helpers must ignore notes, debug insns, `USE`, `CLOBBER`, and unrecognized insns when using attribute hooks, and must keep group-slot accounting consistent with issue-rate and branch-slot restrictions.
- Nop insertion in `sched_finish` is restricted to post-reload non-selective scheduling with `rs6000_sched_groups`.
- AIX function descriptors, TOC saves/restores, and immediate pre-call TOC loads must preserve unwinding and ABI register semantics.
- XCOFF aliases are emitted as labels, not `.set`, to match middle-end expectations and avoid assembler semantic mismatches.
- Target attributes are not allowed to change ABI-affecting properties such as 32/64-bit, endian, or hard/soft floating behavior through regular `valid_target` entries.
- Inlining is allowed only when the callee ISA is a subset of the caller ISA, with explicitly controlled options matching exactly except for deliberately ignored options and IPA-proven unused HTM.
- Longcall PLT sequences depend on specific registers (`r11` or `r12`) matching linker expectations and are protected by UNSPEC markers and call-use records.
- PC-relative code is only considered for ELFv2 medium code model with `OPTION_MASK_PCREL`.
- Address classification rejects nonrepresentable offsets, TLS PC-relative forms, unsupported indexed/non-prefixed forms, and unaligned DS/DQ offsets unless prefixed instructions are available.

## Dependencies

This chunk depends heavily on GCC RTL, tree, cgraph, scheduler, varasm, target-option, and machine-description infrastructure. Visible APIs include `gen_rtx_*`, `emit_insn`, `emit_call_insn`, `emit_move_insn`, `force_reg`, `force_const_mem`, `expand_*`, `rtx_cost`, `recog_memoized`, `get_attr_*`, `GEN_FCN`, `optab_handler`, `section` selection APIs, `assemble_*`, `TREE_*`, `DECL_*`, cgraph function-version APIs, GIMPLE builders, CFG splitting, target option save/restore, and data structures such as `vec`, `auto_vec`, `rtvec`, and hard-register sets.

Machine-description generated functions and attributes are central dependencies: examples include instruction generators such as `gen_popcntdsi2`, `gen_group_ending_nop`, `gen_altivec_*`, `gen_vsx_xxpermdi_v16qi`, `gen_mulv2df3`, and attributes like `type`, `update`, `indexed`, `sign_extend`, `dot`, `var_shift`, `size`, `prefixed`, `cost`, `length`, and `num_insns`.

The code also depends on RS6000/PowerPC target macros and globals defined elsewhere: ABI constants, register numbers, ISA option masks, processor identifiers, cost tables, section variables, TOC macros, TLS models, small-data settings, floating-mode helpers, vector mode predicates, branch-island structures, clone maps, builtin declarations, `target_opts_for_fn`, `rs6000_option_override_internal`, `rs6000_file_start`, stack-layout helpers, and address-legitimacy predicates.

Platform-specific assembly behavior depends on external assembler and linker conventions: AIX/XCOFF CSECT mapping classes, ELFv1 function descriptors, ELFv2 local/global entry behavior, secure PLT and inline PLT sequence editing, Darwin Mach-O symbol stubs and branch islands, GNU attributes, split-stack/exec-stack markers, TLS relocations, and glibc hardware-capability support for multiversioning.

## Risks

The scheduler logic is high risk because it encodes processor-specific dispatch restrictions and uses instruction attributes as a proxy for hardware behavior. Incorrect issue-slot accounting, group termination, costly-dependency classification, or ready-list movement can cause performance regressions, and incorrect nop insertion could affect correctness if group markers or branch-slot assumptions become stale.

TOC, function descriptor, and call expansion logic is ABI-sensitive. Small changes to when the TOC is saved/restored, whether r11/r12/CTR are marked live, or how PLT UNSPECs are formed can break linker relaxation, lazy binding, unwinding, nested-function static chains, or cross-DSO calls.

XCOFF symbol handling is fragile because names can carry dollar signs, mapping-class suffixes, dot-symbol function entries, descriptors, aliases, weak visibility, and TLS classes. The chunk deliberately avoids `.set` for aliases; reintroducing it or changing name stripping can desynchronize assembler output from middle-end alias expectations.

Target option parsing and inlining decisions can silently miscompile if ABI-changing options are accepted in function attributes or if explicit ISA differences are ignored. The HTM IPA exception is intentionally narrow and depends on accurate builtin/inline-asm scanning.

Cost hooks influence instruction selection, combine decisions, scheduling, IRA, and reload. Over- or under-costing direct moves, memory moves, prefixed instruction lengths, unaligned accesses, divides, vector operations, or constants can produce widespread performance shifts or poor allocation choices.

Vector permutation expansion is endian-sensitive. Little-endian selector inversion, operand swapping, pack/merge pattern matching, and mode lowpart conversions must remain consistent with actual AltiVec/VSX element numbering; mistakes here can produce wrong-code rather than just inefficient code.

Software reciprocal/sqrt expansions assume finite non-trapping operands and rely on availability of multiply/FMA-like operations. Using these sequences outside those assumptions or with wrong mode support could violate floating-point semantics.

Address-form classification must align with instruction encodings. Accepting bad DS/DQ alignment, oversized offsets, PC-relative TLS, or unsupported non-prefixed forms would let later pattern matching or reload form invalid assembly.

## Unresolved Cross-Chunk References

- The chunk begins after the start of TOC constant hashing; the full definition of `rs6000_hash_constant`, `toc_hash_struct`, `toc_hasher`, and `toc_hash_table` setup is before line 17398.
- Scheduler globals and enums such as `cached_can_issue_more`, `group_termination`, `rs6000_sched_groups`, `rs6000_sched_costly_dep`, `rs6000_sched_insert_nops`, and several instruction classification declarations are defined or declared outside this range.
- Many target hooks in this chunk are registered elsewhere in `rs6000.cc` or headers; the target hook table and option override setup are not visible here.
- The platform-specific section variables and macros used by ELF, XCOFF, and Darwin code are defined in surrounding target headers or earlier/later parts of this file.
- Function multiversioning depends on `rs6000_clone_map`, `CLONE_*` definitions, `make_dispatcher_decl`, `rs6000_mangle_decl_assembler_name`, CPU builtin setup, and ifunc target support outside this chunk.
- Call expansion relies on machine-description patterns and call insn recognizers outside this range; this chunk builds the RTL but does not show final pattern definitions.
- The requested line range ends in the middle of `address_is_non_pfx_d_or_x`; the rest of that function and subsequent address predicate helpers are in the following chunk.
