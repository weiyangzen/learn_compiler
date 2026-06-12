# Chunk Research: chunk_dfa2ae5499c8_0003

Source path: `sources/gcc/gcc/dwarf2out.cc`  
Line range: 17249-25531

## Scope

This chunk spans the late location-description machinery and the first major DIE-generation layer in `dwarf2out.cc`. It starts in the tail of `mem_loc_descriptor`, continues through RTL/tree-to-DWARF location expression conversion, variable location lists, DWARF procedure generation for factored size expressions, field/member offset computation, constant-value encoding, scalar bounds and array metadata, function/parameter/type DIE emission, and ends just after `gen_inlined_subroutine_die` has created an inlined-subroutine DIE and attached abstract-origin/range/call-site coordinates.

The chunk starts inside `mem_loc_descriptor` and ends inside `gen_inlined_subroutine_die`, so both boundaries depend on adjacent chunks for complete switch handling and block-body emission. The visible code nevertheless contains several central APIs used throughout later DWARF generation.

## APIs And Entry Points

- `concat_loc_descriptor` and `concatn_loc_descriptor` build piecewise location descriptions for `CONCAT` and `CONCATN` RTL, requiring constant-sized pieces.
- `implicit_ptr_descriptor` emits `DW_OP_implicit_pointer` for `DEBUG_IMPLICIT_PTR`, using either an already known DIE reference or a deferred decl reference.
- `loc_descriptor` is the top-level RTL-to-location-description dispatcher for variables, parameters, constants, labels, TLS memory, pieces, implicit pointers, and value expressions.
- `secname_for_decl` chooses the section base for location-list ranges, considering declaration sections, current function sections, cold partitions, and default text.
- `dw_loc_list_1`, `dw_sra_loc_expr`, and `dw_loc_list` convert `var_loc_list` notes into `dw_loc_list_ref` ranges, including SRA piece reconstruction and hot/cold partition splitting.
- `single_element_loc_list_p`, `copy_loc_descr`, `add_loc_descr_to_each`, `prepend_loc_descr_to_each`, and `add_loc_list` are list-composition helpers for location expressions.
- `cst_pool_loc_descr` and `loc_list_for_address_of_addr_expr_of_indirect_ref` provide special handling for constants and address-of-indirect-reference expressions.
- `loc_descr_without_nops` removes redundant `DW_OP_nop` operations while preserving branch targets.
- DWARF procedure support includes `new_dwarf_proc_die`, `is_handled_procedure_type`, `resolve_args_picking`, `function_to_dwarf_procedure`, and `typed_binop_from_tree`.
- `loc_list_from_tree_1`, `loc_list_from_tree`, and `loc_descriptor_from_tree` are the major tree-expression-to-DWARF-expression entry points.
- Field/member helpers include `field_type`, alignment utilities, `round_up_to_align`, `vlr_context`, `field_byte_offset`, and `add_data_member_location_attribute`.
- Attribute helpers include `add_AT_location_description`, `add_accessibility_attribute`, `add_const_value_attribute`, `tree_add_const_value_attribute`, `add_location_or_const_value_attribute`, `add_scalar_info`, `add_bound_info`, `add_subscript_info`, and source/name/linkage helpers.
- Function and type DIE generators in scope include `gen_array_type_die`, `gen_descr_array_type_die`, `retry_incomplete_types`, `record_type_tag`, `gen_enumeration_type_die`, `gen_formal_parameter_die`, `gen_formal_parameter_pack_die`, `gen_formal_types_die`, `gen_type_die_for_member`, `dwarf2out_abstract_function`, `gen_call_site_die`, and `gen_subprogram_die`.
- Variable/block-level generators at the end include `gen_variable_die`, `gen_const_die`, `gen_label_die`, `add_call_src_coords_attributes`, `add_high_low_attributes`, `gen_lexical_block_die`, and the beginning of `gen_inlined_subroutine_die`.

## Control Flow

### RTL Location Descriptors

The chunk opens with the `PARALLEL` case in `mem_loc_descriptor`. It treats `UNSPEC` elements as raw DWARF operations with two operands, recursively lowers non-`UNSPEC` elements with `mem_loc_descriptor`, and appends the resulting operation chain. Unsupported RTL falls through to a checking-only crash or graceful null result. If the variable is explicitly uninitialized, `DW_OP_GNU_uninit` is appended.

`loc_descriptor` then handles whole variable/parameter RTL:

- `SUBREG` delegates to the underlying register when it is a lowpart register subreg.
- `REG` uses register-specific descriptors.
- `MEM` first describes the address with `mem_loc_descriptor`, then tries TLS-specific and constant-pool-avoidance fallbacks.
- `CONCAT`, `CONCATN`, `VAR_LOCATION`, and `PARALLEL` create `DW_OP_piece` sequences.
- scalar and vector constants become `DW_OP_implicit_value` blocks when DWARF version policy allows it.
- symbol and label constants become address expressions followed by `DW_OP_stack_value` for address-sized scalar modes.
- `DEBUG_IMPLICIT_PTR` and `PLUS(DEBUG_IMPLICIT_PTR,const)` become implicit-pointer descriptors.
- final fallback attempts to express scalar RTL as a value expression and append `DW_OP_stack_value`.

Most unsupported forms return null rather than emitting invalid DWARF; checking builds assert on unexpected unlisted generic cases.

### Location Lists And SRA Pieces

`dw_loc_list_1` lowers a single `VAR_LOCATION` note or raw location. It tracks whether the expression computes an address or a value, adds `DW_OP_stack_value` when callers request a location-usable value, and dereferences when callers request a value but only an address is available. It rejects address-size mismatches.

`dw_sra_loc_expr` reconstructs SRA-optimized variables from `EXPR_LIST` pieces. It walks piece nodes, lowers each source location as an address-usable expression, checks that embedded piece operations match the expected piece size, inserts empty piece descriptors for optimized-out holes, handles endian-sensitive bit-piece offsets for memory pieces, and discards the whole descriptor if any piece makes the final layout inconsistent.

`dw_loc_list` walks a `var_loc_list`, creates ranges from a node label to the next label or function end, and emits a second range when a variable location spans hot/cold section partitions. It chooses a range section through `secname_for_decl`, emits forced zero-length parameter locations when needed, and generates location-list symbols only when a loclist representation is required or beneficial.

### Tree Expression Lowering

`loc_list_from_tree_1` is a large dispatcher that converts GCC tree expressions into DWARF expressions or loclists. Important paths visible here:

- `PLACEHOLDER_EXPR` becomes `DW_OP_push_object_address` for variable-length record contexts or `DW_OP_pick` for generic-subrange placeholder arguments.
- `CALL_EXPR` can become a `DW_OP_call4` to a generated DWARF procedure if the callee is a supported size function.
- `VAR_DECL`, `PARM_DECL`, `RESULT_DECL`, and `FUNCTION_DECL` use declaration location lists, direct RTL, early-DWARF `DW_OP_GNU_variable_value`, TLS sequences, or constant values.
- reference and component expressions use `get_inner_reference`, lower the base object, add variable and constant byte offsets, and reject bit offsets that are not byte-aligned.
- integer, polynomial, string, real, complex, and constructor constants are emitted through constant-pool lookup, immediate integer descriptors, or limited record-constructor piece sequences.
- arithmetic, logic, comparisons, min/max, and conditionals are composed from DWARF stack operations, with special handling for unsigned divide/compare, signedness-preserving dereference, wraparound masking, and branch/skip nodes for conditional expressions.

After the switch, the function reconciles requested address/value semantics. It appends `DW_OP_stack_value` for value-as-location cases, rejects requests for addresses when only a value is known, and appends the appropriate dereference operation when an address must be loaded. Signed small dereferences may use `DW_OP_deref_type` plus `DW_OP_convert` when strict signedness is requested and DWARF version permits it.

`loc_list_from_tree` strips redundant nops from every generated expression, while `loc_descriptor_from_tree` enforces the stronger single-expression contract.

### DWARF Procedures

This chunk can translate simple GCC size functions into `DW_TAG_dwarf_procedure` DIEs. `function_to_dwarf_procedure` rejects unsupported return/argument types, non-return bodies, and missing bodies. For valid functions, it lowers the return expression with a `loc_descr_context` that tracks the active procedure, appends an epilogue that leaves only the result on the DWARF stack, resolves argument-relative `DW_OP_pick` offsets with `resolve_args_picking`, removes newly redundant nops, creates the procedure DIE, and stores stack-usage metadata in `dwarf_proc_stack_usage_map`.

`resolve_args_picking_1` performs a control-flow-aware walk over the location operation graph, tracks frame-stack depth before each op, rewrites argument-relative `DW_OP_pick` into `DW_OP_dup`, `DW_OP_over`, or adjusted `DW_OP_pick`, and uses stored stack deltas for nested DWARF procedure calls. Unsupported operations assert because this path is intended for restricted size-function expressions.

### Attributes, Constants, And Layout

`field_byte_offset` computes a field's byte offset as either a native constant or a DWARF expression. It has a special PCC-bitfield path that reconstructs the containing-object offset from bit position, declared field type size, type alignment, and decl alignment. For variable-length record or variant contexts, it can fold in `vlr_context::variant_part_offset` and lower the result expression with `loc_list_from_tree`.

`add_data_member_location_attribute` emits `DW_AT_data_member_location` for fields and base classes. For C++ virtual bases it emits a vtable-based expression. For bit-fields under DWARF 5 it can prefer `DW_AT_data_bit_offset`, removing byte-size/bit-offset attributes when appropriate. Older DWARF versions use either a constant attribute or a `DW_OP_plus_uconst` expression.

`add_const_value_attribute`, `rtl_for_decl_init`, `tree_add_const_value_attribute`, and `tree_add_const_value_attribute_for_decl` encode constant values from RTL or tree initializers. They handle integers, wide integers, floating constants, vectors, string constants, symbol/label addresses as `DW_AT_location` stack values, readonly string MEMs, native-encoded initializer bytes, and early-DWARF symbol mangling. They intentionally reject aggregates, complex values, generic vectors without target modes, unsupported boolean vectors, and references to unused or un-emitted symbols.

`add_location_or_const_value_attribute` chooses between a real `DW_AT_location` and a `DW_AT_const_value` for variables, parameters, and results. It returns early in early-DWARF mode, checks existing attributes, tries constant RTL first, then constant single-element var-location notes, optionally reuses cached location lists for nonlocalized inlined variables, and finally falls back to declaration initializers.

### Bounds, Arrays, Types, And Parameters

`add_scalar_info` is the scalar attribute policy engine. It strips conversions, prefers constants when allowed, can emit references to existing decl/member DIEs with location/const attributes, and otherwise tries single-expression DWARF loc expressions. If expression lowering yields a non-single loclist and references are allowed, it creates an artificial variable DIE to hold the loclist and references that DIE.

`lower_bound_default`, `add_bound_info`, and `add_subscript_info` encode array subrange bounds. Defaults differ by source language and DWARF version. Existing subrange DIEs are reused when possible. For fixed bounds, the lower bound can be omitted if it matches the language default; otherwise bounds can be constants, expression locations, or references.

`gen_array_type_die` emits ordinary array/vector/string-type DIEs. It collapses nested arrays except for Ada, handles Fortran character arrays as `DW_TAG_string_type`, sets vector and Fortran ordering attributes, emits subranges, references the element type, annotates single-bit boolean vector stride/element bit size, and adds GNAT descriptive type, artificial, pubtype, alignment, and BTF tag metadata.

`gen_descr_array_type_die` emits descriptor-backed array types from language hook metadata. It supports data location, associated/allocated flags, stride, DWARF 5 rank/generic subranges with placeholder arguments, dimension bounds/stride, element type, pubtype, and alignment.

`gen_enumeration_type_die` creates or completes enum DIEs, including reverse-endian companion DIEs, scoped enum flags, opaque/declaration handling, encoding, byte size, alignment, underlying type, source/accessibility coordinates, enumerator child DIEs, wide enumerator constants, GNAT descriptive type, artificial flag, and pubtype registration.

`gen_formal_parameter_die`, `gen_formal_parameter_pack_die`, and `gen_formal_types_die` emit parameter DIEs for declarations, definitions, function types, method object pointers, and C++ parameter packs. They reconcile reused DIEs, concrete instances with `DW_AT_abstract_origin`, type attributes, artificial flags, locations/const values, BTF declaration tags, nameless formal type placeholders, and trailing unspecified-parameters DIEs.

### Functions, Variables, Blocks, And Calls

`gen_subprogram_die` is the central function DIE generator in this chunk. It distinguishes declarations from definitions/specifications, reuses early DIEs when possible, creates specification DIEs for out-of-class or namespace definitions, handles concrete inline/clone DIEs with abstract origins, emits names, linkage, source coordinates, public/prototype/type/virtual/artificial/noreturn/alignment/accessibility attributes, and adds declaration-only C++ attributes such as explicit/deleted/defaulted/ref-qualifier flags.

For non-external late definitions, it attaches code ranges or low/high PC attributes, including hot/cold partition range lists and a DWARF 2 compatibility fallback that creates a secondary-section subprogram DIE. It emits `DW_AT_frame_base` using `DW_OP_call_frame_cfa` when available or a loclist synthesized from CFI, computes `frame_pointer_fb_offset`, emits static-link expressions for nested functions, and resolves variable values.

The same function emits template parameter DIEs during early DWARF, parameter DIEs or formal type DIEs depending on declaration status, optional unspecified-parameters children, calling convention attributes, result/local/block DIEs via `decls_for_scope`, DWARF 5 call-site/call-site-parameter DIEs from `call_arg_locations`, call target or clobbered-target expressions, and call-all/tail-call summary flags. It clears call-site global state after use and marks used types.

`gen_variable_die` handles ordinary variables, C++ static data members, inline static data members, local statics, concrete inline instances, and Fortran COMMON members. It can create `DW_TAG_common_block`, `DW_TAG_member`, or `DW_TAG_variable` DIEs, reuse or complete early DIEs, create specification DIEs, attach abstract origins, type/linkage/source/accessibility/alignment/external/artificial/declaration attributes, emit locations or constants, and add `DW_AT_const_expr`/GNU inline metadata when allowed.

`gen_const_die` and `gen_label_die` cover named constants and labels. Label DIEs can still receive low_pc labels for deleted source labels and deleted debug labels during late DWARF.

`add_high_low_attributes` attaches block range information. It handles inline-entry labels and GNU entry views from `inline_entry_data_table`, optimizes duplicate range-list tails against parent/superblock ranges, emits range-list heads for fragmented blocks, and falls back to generated begin/end block labels. `gen_lexical_block_die` uses this for concrete lexical blocks and then delegates local declarations to `decls_for_scope`.

The visible start of `gen_inlined_subroutine_die` creates a `DW_TAG_inlined_subroutine`, optionally equates the block for call-argument or inline-entry tracking, attaches abstract origin, block ranges, and call source coordinates. The rest of inlined block/parameter merging is in the next chunk.

## State

- `dwarf_version` and `dwarf_strict` gate many operations: implicit pointers, implicit values, DWARF procedures, typed dereferences, data-bit offsets, generic subranges, call-site attributes, alignment, defaulted/deleted/ref attributes, and extension opcodes.
- `early_dwarf` splits behavior between early skeleton/type/declaration emission and late location/range emission. Many location paths return early or defer details during early DWARF.
- `used_rtx_array` records RTL constants/symbols referenced by emitted DWARF expressions so later address resolution can keep or rewrite them.
- `cached_dw_loc_list_table` caches generated loclists for reused nonlocalized variables in inlined subroutines.
- `dwarf_proc_stack_usage_map` records stack deltas for generated `DW_TAG_dwarf_procedure` DIEs so callers can compute stack effects.
- `ranges_table` stores range-list entries and is inspected by `add_high_low_attributes` to reuse parent range-list tails.
- `inline_entry_data_table` maps inlined outer blocks to entry labels/views and is consumed when block/inlined-subroutine DIEs are generated.
- `call_arg_locations`, `call_arg_loc_last`, `call_site_count`, and `tail_call_site_count` are consumed and reset by `gen_subprogram_die`.
- `frame_pointer_fb_offset` and `frame_pointer_fb_offset_valid` are updated after function frame-base emission for later frame-base-relative location expressions.
- `common_block_die_table` groups Fortran COMMON variables under shared `DW_TAG_common_block` DIEs.
- `deferred_asm_name` stores DIEs waiting for assembler names before linkage-name attributes can be emitted.
- `incomplete_types` is retried and cleared by `retry_incomplete_types`.
- The code reads global option/language state including `debug_info_level`, `debug_column_info`, `debug_variable_location_views`, `debug_inline_points`, `flag_describe_dies`, `flag_generate_lto`, `flag_generate_offload`, `gnat_encodings`, `in_lto_p`, `in_cold_section_p`, `current_function_decl`, and `cfun`.

## Dependencies

- Earlier location primitives: `new_loc_descr`, `add_loc_descr`, `mem_loc_descriptor`, `reg_loc_descriptor`, `tls_mem_loc_descriptor`, `new_addr_loc_descr`, `int_loc_descriptor`, `uint_loc_descriptor`, `loc_list_plus_const`, `base_type_for_mode`, `convert_descriptor_to_mode`, `loc_list_from_uint_comparison`, and `parameter_ref_descriptor`.
- Earlier DIE/attribute utilities: `new_die`, `new_die_raw`, `add_AT_*`, `get_AT`, `remove_AT`, `lookup_decl_die`, `lookup_type_die`, `lookup_block_die`, `equate_decl_number_to_die`, `equate_type_number_to_die`, `equate_block_to_die`, `add_AT_specification`, `add_AT_external_die_ref`, `modified_type_die`, and pubname/pubtype helpers.
- Earlier output/range helpers: `new_loc_list`, `gen_llsym`, `maybe_gen_llsym`, `add_ranges`, `add_ranges_by_labels`, `add_AT_low_high_pc`, `note_rnglist_head`, `lookup_filename`, and line/view support.
- Later or external generation functions called here: `gen_type_die`, `gen_field_die`, `gen_decl_die`, `decls_for_scope`, `force_decl_die`, `get_context_die`, `resolve_variable_values`, `maybe_gen_btf_type_tag_dies`, `maybe_gen_btf_decl_tag_dies`, and `gen_generic_params_dies`.
- GCC middle-end/tree/RTL services: `get_inner_reference`, `DECL_RTL_IF_SET`, `DECL_INCOMING_RTL`, `expand_expr`, `native_encode_initializer`, `initializer_constant_valid_p`, `walk_tree`, `targetm` hooks, `cgraph_node`, `varpool_node`, CFI lookup helpers, block fragment macros, and language hooks.
- Language-specific dependencies include C/C++/Fortran/Ada/Rust/D helpers, GNAT descriptive types and encodings, C++ virtual-base/vtable conventions, parameter-pack hooks, enum underlying-type hooks, array descriptor hooks, and Fortran COMMON detection.

## Risks And Edge Cases

- Location generation intentionally degrades to null for many unsupported forms. Callers must treat null as "omit debug location" rather than "location is empty"; confusing those states can produce misleading debug info.
- Piece handling is fragile around variable-size modes, SRA holes, endian-dependent bit offsets, and embedded piece operations. `dw_sra_loc_expr` discards the whole descriptor when consistency checks fail to avoid malformed piece layouts.
- `add_loc_list` only merges simple cases where at most one side has multiple entries. Complex multi-entry arithmetic returns null, reducing debug coverage for expressions that vary over program ranges.
- `loc_descr_without_nops` mutates branch target pointers while freeing skipped nop nodes. Incorrect preservation of final/target nops would break `DW_OP_bra` or `DW_OP_skip` destinations.
- DWARF procedure generation assumes restricted, mostly acyclic size-function call graphs. The comment explicitly notes possible infinite recursion for cyclic call graphs but considers it unlikely for size functions.
- Signedness handling is incomplete by admission in `loc_list_from_tree_1`; strict signedness paths cover only selected dereference and comparison cases.
- TLS debug expressions vary across target TLS support, emutls support, strict DWARF, local binding, and DWARF 5 `DW_OP_form_tls_address` availability. External nonlocal TLS symbols are rejected.
- Bit-field layout depends on target macros such as `PCC_BITFIELD_TYPE_MATTERS`, endian settings, type/decl alignment, and constant bit offsets. Dynamic bit offsets are mostly unsupported.
- Constant-value emission must avoid references to symbols or string constants that will not be output; `reference_to_unused` and later address resolution are safety mechanisms.
- Early vs late DWARF behavior is subtle. Early DIEs often lack location/range attributes and are later reused, completed, or converted into specification/concrete DIEs. Incorrect old-DIE reuse can duplicate declarations or miss late locations.
- `gen_subprogram_die` combines namespace/class declarations, inline abstract origins, LTO external references, hot/cold ranges, frame-base emission, parameters, call-site notes, and local scopes. Small changes can affect debugger visibility across many languages and optimization modes.
- `gen_variable_die` has separate paths for C++ inline static members, static data-member specifications, Fortran COMMON, local statics, global register variables during early DWARF, and abstract-origin instances. These cases share old-DIE state but have different tag and attribute rules.
- Range-list tail reuse in `add_high_low_attributes` indexes into `ranges_table` using assumptions about superblock fragment order. The assertions protect checking builds, but release builds rely on the same invariants.
- The chunk end cuts off `gen_inlined_subroutine_die`, so any summary of inlined-subroutine body/parameter merging is incomplete from this chunk alone.

## Unresolved Cross-Chunk References

- The beginning of `mem_loc_descriptor` is before line 17249. Its handling of most RTL opcodes, frame-base-relative expressions, TLS pieces, typed stack operations, and `VAR_INIT_STATUS` setup is required to fully understand the opening `PARALLEL` tail.
- Low-level DWARF operation sizing/output, DIE allocation, attribute storage, string/address tables, range-list emission, and base type construction are defined earlier in `dwarf2out.cc`.
- `loc_list_from_tree_1` calls many helpers defined outside this range, including unsigned-comparison loclist builders, mode conversion, constant-pool lookup support, and address-resolution mechanisms.
- `gen_field_die`, pointer-to-member type generation, compile-unit DIE generation, inheritance/variant/member/type DIE generation, `gen_block_die`, `decls_for_scope`, namespace/import handling, and the full `gen_decl_die` dispatcher are in later chunks.
- The rest of `gen_inlined_subroutine_die` continues after line 25531 and should explain how the extra inliner-created parameter setup block is merged with the actual inlined function body.
- Runtime initialization/finalization of global tables such as `cached_dw_loc_list_table`, `dwarf_proc_stack_usage_map`, `used_rtx_array`, `ranges_table`, and `inline_entry_data_table` occurs outside this chunk.

## Chunk Integration Notes

- Treat this chunk as the bridge between expression/location lowering and DIE construction. Earlier chunks provide raw DWARF primitives; later chunks consume these helpers to emit fields, records, namespaces, imports, and final declarations.
- For a merged per-file report, `loc_list_from_tree_1`, `add_scalar_info`, `gen_subprogram_die`, and `gen_variable_die` should be called out as major control-flow hubs.
- The file-level report should separate three related but distinct concerns visible here: DWARF expression generation, DWARF attribute selection, and DIE graph reconciliation/reuse across early/late/debug optimization phases.
