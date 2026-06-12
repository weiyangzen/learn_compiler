# Research: sources/gcc/gcc/dwarf2out.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_01d0c240e331_0001: lines 1-8841
- chunk_d9439e15f2e6_0002: lines 8842-17248
- chunk_dfa2ae5499c8_0003: lines 17249-25531
- chunk_b91e4c87b0fc_0004: lines 25532-33933
- chunk_c623797a4db7_0005: lines 33934-33961

## Synthesized Findings

### chunk_01d0c240e331_0001 lines 1-8841

# Chunk Research: chunk_01d0c240e331_0001

Source path: `sources/gcc/gcc/dwarf2out.cc`
Line range: 1-8841

## Scope and Role

This chunk begins GCC's DWARF2/DWARF3+/DWARF5 debug information backend. It covers the file prologue, target and GCC subsystem includes, global section/string/DIE state, the complete frame-unwind emission entry points used by GCC debug hooks, DWARF location-expression construction and output helpers, the primary debug hook tables, the central DIE/attribute/range/location-list data model, DIE lookup and graph manipulation helpers, variable-location accumulation, debug dump/validation utilities, type-unit checksum generation, and most of the COMDAT/type-unit extraction machinery.

The chunk is not a complete view of `dwarf2out.cc`: many declared APIs and later-phase emitters are only prototyped here and implemented after line 8841. The visible portion establishes the state and low-level helpers consumed by later DIE generation, line table output, range/list emission, macro handling, finalization, and pruning code.

## Visible APIs and Entry Points

- Debug hook entry points defined in this chunk include `dwarf2out_begin_prologue`, `dwarf2out_vms_end_prologue`, `dwarf2out_vms_begin_epilogue`, `dwarf2out_end_epilogue`, `dwarf2out_frame_finish`, `dwarf2out_switch_text_section`, `dwarf2out_set_demangle_name_func`, `dwarf2out_alloc_current_fde`, `dwarf2out_die_ref_for_decl`, and `dwarf2out_register_external_die`.
- The exported hook tables `dwarf2_debug_hooks` and `dwarf2_lineno_debug_hooks` bind GCC's generic debug interface to this backend. The full hook table references many functions only forward-declared in this chunk, including source line, macro, block, declaration, var-location, inline-entry, init, finish, and type-declaration handlers.
- Location-expression helpers visible here include `new_loc_descr`, `add_loc_descr`, `loc_descr_equal_p`, `loc_descr_plus_const`, `new_reg_loc_descr`, `loc_list_plus_const`, `size_of_loc_descr`, `size_of_locs`, `output_loc_sequence`, `output_loc_sequence_raw`, `build_span_loc`, `build_cfa_loc`, `build_cfa_aligned_loc`, `dw_addr_op`, and `new_addr_loc_descr`.
- DIE and attribute helpers visible here include `add_dwarf_attr`-style routines such as `add_AT_flag`, `add_AT_int`, `add_AT_unsigned`, `add_AT_wide`, `add_AT_double`, `add_AT_vec`, `add_AT_data8`, `add_AT_low_high_pc`, `add_AT_string`, `add_filepath_AT_string`, `add_AT_die_ref`, `change_AT_die_ref`, `add_AT_specification`, `add_AT_loc`, `add_AT_loc_list`, `add_AT_view_list`, `add_AT_addr`, `add_AT_file`, `add_AT_symview`, `add_AT_lbl_id`, `add_AT_lineptr`, `add_AT_macptr`, and `add_AT_range_list`.
- Lookup and query helpers include `comp_unit_die`, `get_ref_die_offset_label`, `get_base_type_offset`, `get_ref_die_offset`, `lookup_type_die`, `lookup_type_die_strip_naming_typedef`, `lookup_decl_die`, `lookup_block_die`, `lookup_decl_loc`, `get_AT`, `get_AT_low_pc`, `get_AT_string`, `get_AT_flag`, `get_AT_unsigned`, `get_AT_ref`, and `get_AT_file`.
- DIE tree manipulation helpers include `new_die_raw`, `new_die`, `add_child_die`, `add_child_die_after`, `remove_child_with_prev`, `replace_child`, `move_all_children`, `remove_child_TAG`, `reparent_child`, `splice_child_die`, `clone_die`, `clone_tree`, `clone_as_declaration`, `copy_ancestor_tree`, `copy_declaration_context`, `generate_skeleton`, `remove_child_or_replace_with_skeleton`, and `break_out_comdat_types`.
- Type-unit/checksum helpers include `loc_checksum`, `attr_checksum`, `die_checksum`, `checksum_sleb128`, `checksum_uleb128`, `checksum_die_context`, `loc_checksum_ordered`, `attr_checksum_ordered`, `collect_checksum_attributes`, `die_checksum_ordered`, `generate_type_signature`, `same_loc_p`, `same_dw_val_p`, `same_attr_p`, `same_die_p`, `is_type_die`, `is_template_parameter`, `is_template_instantiation`, and `should_move_die_to_comdat`.
- The chunk ends mid-definition of `clone_tree_partial`; only its signature, locals, and opening declarations are visible.

## Core State and Data Structures

- Section state is held in global `section *` variables for `.debug_info`, skeleton info, abbreviations, aranges, addr, macro/macinfo, line, loc, pubnames/pubtypes, strings, ranges/rnglists, and frame sections. Target macros can override the concrete section names and label prefixes.
- Frame-unwind state includes `fde_vec`, `current_unit_personality`, `do_eh_frame`, function begin/end labels, cold/hot section tracking, ignored-debug text ranges, and the per-function `dw_fde_node` stored in `cfun->fde`.
- String state includes `indirect_string_node`, `debug_str_hash`, `debug_line_str_hash`, `skeleton_debug_str_hash`, and `dw2_string_counter`. Strings are ref-counted and later assigned inline, `strp`, `line_strp`, or indexed forms depending on target and split-DWARF mode.
- Address-table state uses `addr_table_entry` keyed by RTL address, TLS-DTP-relative RTL address, or label. Split DWARF turns address/location attributes into `addrx`/GNU indexed references with `NO_INDEX_ASSIGNED` until final indexing.
- Line table state uses `dw_line_info_entry` and `dw_line_info_table`, including current file/line/column/discriminator state and location-view counters. The `zero_view_p` bitmap records assembler view labels known to denote view zero.
- DIE state is represented by `die_node`: circular sibling child lists, parent pointer, attributes vector, optional symbol/type-unit identity, offset, abbreviation, mark bits, declaration id, tag, and flags for perennial/comdat/external-offset/removed state.
- Cross-reference maps include `decl_die_table`, `common_block_die_table`, `variable_value_hash`, `decl_loc_table`, `cached_dw_loc_list_table`, `external_die_map`, and the transient declaration-copy hash table used while constructing type units.
- Variable location state uses `var_loc_node`, `var_loc_list`, and `call_arg_loc_node`. Piecewise locations are encoded as `EXPR_LIST` chains, with special handling for debug expressions that name subobjects.
- Type-unit state includes `comdat_type_node`, `comdat_type_list`, `skeleton_chain_node`, and helper tables for copied declarations and copied `DW_TAG_dwarf_procedure` DIEs.

## Control Flow

- Frame emission starts when GCC calls `dwarf2out_begin_prologue`. It emits a function begin label, allocates or reuses the current FDE, initializes section/function metadata, optionally emits the source line, and either emits assembler `.cfi_startproc` or records a unit-wide EH personality for later table emission.
- Function end handling in `dwarf2out_end_epilogue` clears variable-location caches, emits `.cfi_endproc` if assembler CFI is used, emits the function end label, records the FDE end label, and updates ignored-debug section range markers.
- `dwarf2out_switch_text_section` splits an FDE into first and second ranges when hot/cold text sections are used. It closes assembler CFI for the previous section, marks ignored-debug ranges, switches section, restarts CFI, switches variable-location section state, and updates the current line-info table.
- `dwarf2out_frame_finish` emits `.debug_frame` when target debug unwind info is DWARF2 and emits `.eh_frame` when any function needed EH unwind data.
- `output_call_frame_info` controls CIE/FDE emission. It filters unnecessary EH FDEs, builds augmentation strings for personality/LSDA/FDE encoding, writes the CIE, emits CIE CFI, then calls `output_fde` for each FDE and possible second section. `output_fde` writes the FDE header, address range, optional LSDA augmentation, selected CFI slice, optional table reference, and final alignment.
- Location descriptor output is two-phase: `size_of_locs` computes expression sizes and branch target offsets, then `output_loc_sequence` or raw `.cfi_escape` output emits opcode bytes and operands. Register operands are remapped through `DWARF2_FRAME_REG_OUT` for unwind contexts.
- Attribute creation follows a consistent pattern: build a stack `dw_attr_node`, set `dw_attr`, `val_class`, optional index entry, and union payload, then push through `add_dwarf_attr`. `flag_checking` rejects duplicate attributes on one DIE.
- DIE creation either attaches directly to a parent or places the DIE in `limbo_die_list` for later ancestry resolution. Late limbo creation is tightly constrained, with exceptions for units, early DWARF, nested functions/types, and LTO.
- LTO/external DIE references are handled by registering a symbol plus offset in `external_die_map`, then lazily creating a stub DIE with `DW_AT_abstract_origin` pointing to an external fake DIE when `lookup_decl_die` or `lookup_block_die` cannot find a local DIE.
- COMDAT type extraction recursively finds movable type DIEs, creates a new type-unit DIE, generates a type signature, copies declaration context into the type unit, replaces or removes the original child from the main CU, moves the actual type DIE under the new unit, and copies referenced `DW_TAG_dwarf_procedure` DIEs so location-expression calls remain intra-section.

## Dependencies

- This chunk depends heavily on GCC core headers and runtime data: `tree`, `rtl`, `function`, `varasm`, `output`, `targetm`, `lang_hooks`, `global_options`, `crtl`, `cfun`, `current_function_decl`, `current_function_funcdef_no`, and section/assembler output APIs.
- DWARF constants, forms, tags, attributes, location atoms, CFI opcodes, and debug hook declarations come from GCC DWARF headers such as `dwarf2out.h`, `dwarf2asm.h`, and related target headers.
- Target hooks are central: frame encodings, section switching, output of TLS DTP-relative relocations, unwind labels, CFI support, reset-location-view behavior, and default line/view assembler support all flow through `targetm` or `targetm_common`.
- Several visible routines call functions implemented later in this same file, including `output_cfi`, `dwarf2out_source_line`, `var_location_switch_text_section`, `set_cur_line_info_table`, `asm_outputs_debug_line_str`, `get_AT`, `view_list_to_loc_list_val_node`, `is_unit_die`, `generate_type_signature`, `calc_base_type_die_sizes`, `hash_loc_operands`, `add_desc_attribute`, and many DIE generation/output routines listed in the prototype block.
- MD5-based type signatures depend on `md5.h`, `inchash::hash`, deterministic operand hashing, and careful ordering of selected attributes.
- Memory is allocated through GCC's garbage-collected `ggc_*` APIs and `vec<..., va_gc>` containers; some transient tables use `XCNEW`/freeing hash-table traits.

## Risks and Invariants

- The DIE child list is circular and non-obvious: `die_child` points to the last child, while the first child is `die_child->die_sib`. All remove/replace/splice helpers rely on callers passing a correct predecessor. A stale predecessor corrupts the tree.
- The chunk mixes normal object output, split DWARF, skeleton units, LTO, early DWARF, and target-specific XCOFF/VMS behavior. Small changes to form selection or section choice can break consumers on a subset of targets.
- Many routines assert that DIE offsets or address-table indices have already been assigned. Calling size/output helpers before offset/index assignment can hit `gcc_assert` or produce invalid references.
- String form selection is refcount-sensitive. Removing attributes decrements string refcounts, and early-LTO reset logic clears previously chosen indirect forms; missing one path can cause poor forms, stale labels, or invalid split-DWARF indexes.
- Location expression support is split between debug-info output and unwind/raw output. Raw CFI output rejects addresses and several complex DWARF operations; accidentally routing symbolic debug expressions through raw output is unsafe.
- Register-number remapping must preserve LEB128 size in unwind contexts. The code asserts equal encoded width after `DWARF2_FRAME_REG_OUT`, so target register maps that change encoded length can fail.
- Variable location piece tracking has hard limits and filters for debug-expression subobjects, ignored/static base decls, zero-sized pieces, and bit ranges above 256. This avoids oversized or invalid piece lists but can silently drop locations.
- COMDAT extraction mutates the main DIE tree while iterating through circular sibling lists. The `prev`, `next`, replacement skeleton, and declaration-copying logic are fragile and rely on marks, declaration status, and template-instantiation tests.
- Type signatures intentionally ignore or normalize some data, such as producer strings, some references, and selected child/member cases. This improves cross-CU stability but risks signature collisions or missed semantic differences if the chosen attributes are incomplete.
- `copy_dwarf_procs_ref_in_attrs` has a `switch` without an explicit `break` after rewriting a DWARF procedure call operand; it falls into `default: break`, which is currently harmless but easy to misread during maintenance.

## Unresolved Cross-Chunk References

- Line 8841 stops inside `clone_tree_partial`; its body, callers after the COMDAT splitter, and the rest of declaration-copy/pruning logic continue in the next chunk.
- Most high-level DIE generation functions (`gen_*_die`, `decls_for_scope`, `dwarf2out_decl`, type/variable/subprogram emitters) are only forward-declared here and require later chunks to explain how the helpers are applied to GCC trees.
- Output finalization routines for `.debug_info`, abbreviations, ranges, locations, line tables, pubnames/pubtypes, string tables, macro sections, skeleton units, and split-DWARF indexes are only prototyped here.
- The implementations of `output_cfi`, CFI vector construction, `dwarf2out_do_frame`, `dwarf2out_do_cfi_asm`, and target-specific CFI lowering are outside this visible range or in other files.
- The chunk references `lookup_filename`, `maybe_emit_file`, file table ordering, current line-info table management, and source-line emission, but their implementations are later.
- Pruning APIs (`prune_unused_types_*`) are prototyped and partially motivated by skeleton/type-unit logic, but their actual mark-and-sweep behavior is outside this range.
- External DIE/LTO behavior depends on later finalization and LTO streaming paths to decide when offsets are computed, when symbols are assigned, and how imported early debug information is reconciled.


### chunk_d9439e15f2e6_0002 lines 8842-17248

# Chunk Research: chunk_d9439e15f2e6_0002

Source path: `sources/gcc/gcc/dwarf2out.cc`  
Line range: 8842-17248

## Scope Summary

This chunk covers a large middle slice of GCC's DWARF generator. It starts inside the helper logic for cloning DIE subtrees into COMDAT/type units, then covers DIE marking, external-reference optimization, abbreviation-table construction and optimization, DIE sizing and output, compilation/type/skeleton unit emission, pubnames/pubtypes/aranges/ranges/rnglists emission, `.debug_line` file and line table emission, base/modified type DIE construction, C++ generic/template parameter DIEs, BTF annotation DIE sharing, and the first large portion of RTL-to-DWARF expression lowering in `mem_loc_descriptor`.

The line range ends in the middle of `mem_loc_descriptor`, after many RTL cases have been handled but before the function's default/finalization logic is visible.

## APIs and Entry Points

- `copy_decls_walk`, `collect_skeleton_dies`, and `copy_decls_for_unworthy_types` copy referenced incomplete or otherwise non-COMDAT-worthy type declarations into a type unit, preserving references through a `decl_hash_type` map from original DIEs to copied DIEs.
- `add_sibling_attributes`, `output_location_lists`, `assign_location_list_indexes`, and `output_loclists_offsets` walk DIE trees to add sibling references and emit/index location-list payloads.
- `optimize_external_refs`, `optimize_external_refs_1`, `lookup_external_ref`, and `dwarf2_build_local_stub` collect repeated external type DIE references and optionally create local stub DIEs so later references can use smaller local forms.
- `build_abbrev_table`, `optimize_abbrev_table`, `optimize_implicit_const`, `die_abbrev_cmp`, `output_die_abbrevs`, and `output_abbrev_section` build, sort, and emit DWARF abbreviation entries.
- `constant_size`, `size_of_die`, `calc_die_sizes`, and `calc_base_type_die_sizes` size encoded DIEs and assign DIE offsets.
- `mark_dies`, `unmark_dies`, and `unmark_all_dies` maintain `die_mark` state used to decide local vs external references.
- `value_format`, `output_value_format`, `output_die`, `output_range_list_offset`, `output_loc_list_offset`, `output_view_list_offset`, `output_attr_index_or_value`, `output_signature`, and `output_discr_value` encode DIE attributes into assembler output.
- `new_loc_list`, `loc_list_has_views`, `gen_llsym`, `maybe_gen_llsym`, `skip_loc_list_entry`, `dwarf2out_maybe_output_loclist_view_pair`, and `output_loc_list` build and emit `.debug_loc`/`.debug_loclists` entries, including view support and DWARF 5 LLE encodings.
- `output_dwarf_version`, `output_compilation_unit_header`, `output_comp_unit`, `output_skeleton_debug_sections`, and `output_comdat_type_unit` emit compilation, skeleton, split, and type unit records.
- `want_pubnames`, `add_AT_pubnames`, `dwarf2_name`, `add_pubname_string`, `add_pubname`, `add_enumerator_pubname`, `add_pubtype`, `output_pubname`, `output_pubnames`, and `output_pubtables` maintain and emit `.debug_pubnames`/`.debug_pubtypes` and GNU pubnames flags.
- `size_of_aranges`, `output_aranges`, `add_ranges_num`, `add_ranges`, `note_rnglist_head`, `add_ranges_by_labels`, `output_ranges`, `index_rnglists`, and `output_rnglists` manage aranges, legacy ranges, and DWARF 5 rnglists.
- `file_info`, `dir_info`, `file_info_cmp`, `file_name_acquire`, `output_line_string`, `output_file_names`, `output_one_line_info_table`, and `output_line_info` sort source-file data and emit `.debug_line` prologues and opcodes.
- `base_type_die`, `is_cxx_auto`, `is_base_type`, `simple_type_size_in_bits`, `offset_int_type_size_in_bits`, `subrange_type_die`, `decl_quals`, `get_nearest_type_subqualifiers`, `qualified_die_p`, `long_double_as_float128`, and `modified_type_die` translate GCC tree types into DWARF type DIEs.
- `annotation_node_hasher::hash`, `annotation_node_hasher::equal`, `hash_btf_tag`, `gen_btf_tag_dies`, `maybe_gen_btf_type_tag_dies`, and `maybe_gen_btf_decl_tag_dies` create shareable `DW_TAG_GNU_annotation` chains for `btf_type_tag` and `btf_decl_tag`.
- `gen_generic_params_dies`, `generic_parameter_die`, and `template_parameter_pack_die` emit C++/generic template parameter DIEs and defer non-type template argument constants when necessary.
- `debugger_reg_number`, `add_loc_descr_op_piece`, `reg_loc_descriptor`, `one_reg_loc_descriptor`, `multiple_reg_loc_descriptor`, `int_loc_descriptor`, `uint_loc_descriptor`, comparison/minmax/bit-operation helpers, and the visible part of `mem_loc_descriptor` lower RTL locations and expressions into `dw_loc_descr_ref` chains.

## Control Flow

COMDAT/type-unit copying starts by marking a unit, collecting existing skeleton DIEs, then recursively scanning attributes for unmarked DIE references. When a referenced DIE has not already been copied, the code clones it, optionally clones children and ancestor context, marks the clone tree, inserts it into the new unit, rewrites the original attribute to point at the copy, and recursively scans newly added context.

Unit emission follows a staged pipeline. `output_comp_unit` marks DIEs in the CU, optimizes external references, builds abbreviations, optionally optimizes abbreviation numbering and implicit constants, calculates DIE offsets from the correct header size, switches to the proper section, emits CU headers and DWO ids, and recursively emits DIE attributes/children. Type units use a similar mark/optimize/build/size/emit path in `output_comdat_type_unit`, but select COMDAT/linkonce sections keyed by the type signature. Skeleton units remove attributes that live in the full DWO unit, emit a specialized skeleton header, emit the skeleton DIE, and build a minimal skeleton abbrev section.

Attribute encoding is selected in `value_format` from the attribute value class, DWARF version, split-DWARF mode, index assignment state, address/offset sizes, and target-specific constraints. `size_of_die` mirrors these decisions to compute offsets before output. `output_die` then uses the same class distinctions to write bytes, offsets, signatures, strings, loclists, rangelists, discriminants, and recursive children, followed by a null child terminator when needed.

Location list emission first filters unusable entries, optionally writes a separate view list, then chooses among DWARF 5 LLE forms based on split-DWARF, assembler LEB128 support, whether code is confined to one text section, and whether adjacent entries can share a base address. For pre-DWARF-5 and GNU split-DWARF formats it emits older range pairs or GNU start/length entries.

Range and line-table output are also version dependent. Legacy `.debug_ranges` writes address pairs or terminators. DWARF 5 `.debug_rnglists` emits a header, optional split-DWARF offset table, labels for referable list heads, and chooses `DW_RLE_*` forms based on split-DWARF, LEB128 support, function-section multiplicity, and base-address reuse. `.debug_line` output emits DWARF 5 directory/file entry formats when applicable, otherwise legacy nul-terminated tables, then emits line program opcodes from per-section line tables.

Type lowering through `modified_type_die` is recursive and cache-aware. It first honors language-provided debug replacement types, normalizes supported qualifiers by DWARF version, reuses already-known qualified DIEs when possible, handles typedef/original-type relationships, constructs qualifier wrapper chains in canonical order, creates pointer/reference/subrange/base/array/function/vector type DIEs, records type-to-DIE mappings before recursing into pointed-to or element types, attaches names, BTF annotations, GNU descriptive type attributes, artificial flags, and pubtypes.

The visible `mem_loc_descriptor` flow delegates target-specific address simplification first, rejects incompatible modes, then switches over RTL codes. It recursively emits descriptors for registers, memory, constants, arithmetic, shifts, comparisons, min/max, bit extraction, conditional expressions, float/int conversion, bit operations, TLS addresses, entry values, and debug parameter refs. It frequently falls back to `NULL` when DWARF version, strictness, target hooks, expression shape, or mode width make an expression unrepresentable.

## State and Data Structures

- DIE state: `die_mark`, `die_abbrev`, `die_offset`, `die_child`, `die_sib`, `die_parent`, `die_attr`, `comdat_type_p`, and `die_id` are mutated or relied upon throughout copying, sizing, abbrev generation, and output.
- Global offset/index state: `next_die_offset`, `loc_list_idx`, `rnglist_idx`, `output_line_info_generation`, and location/range entry indexes are assigned during preparatory passes and consumed during output.
- Abbreviation optimization state: `abbrev_opt_start`, `abbrev_opt_base_type_end`, `abbrev_usage_count`, and `sorted_abbrev_dies` exist only across `build_abbrev_table`/`optimize_abbrev_table`.
- Tables/vectors: `abbrev_die_table`, `base_types`, `pubname_table`, `pubtype_table`, `ranges_table`, `ranges_by_label`, `file_table`, line-info vectors, `fde_vec`, `used_rtx_array`, address-index tables, string hashes, and BTF annotation hash tables are read or updated.
- Split/skeleton state: `dwarf_split_debug_info`, `skeleton_debug_str_hash`, skeleton/debug section labels, DWO ids, address tables, and range index marker `DW_RANGES_IDX_SKELETON` influence section selection and attribute forms.
- Type state: GCC `tree` variants, qualifiers, type attributes, language hooks, `TYPE_MAIN_VARIANT`, type-to-DIE maps, and pubtype tables coordinate recursive DIE creation and sharing.
- RTL location state: `cfun->fde`, `crtl` frame/DRAP data, register elimination, target register numbering, TLS hooks, constant-pool markings, and target delegitimization hooks control whether an RTL can be represented.

## Dependencies

This chunk depends on earlier definitions of core DWARF structures (`dw_die_ref`, `dw_attr_node`, `dw_loc_descr_ref`, `dw_loc_list_ref`, `dw_ranges`, `comdat_type_node`, `pubname_entry`), allocation helpers (`new_die`, `new_die_raw`, `clone_die`, `clone_as_declaration`, `add_child_die`, `add_child_die_after`), attribute accessors/mutators (`AT_class`, `AT_ref`, `add_AT_*`, `get_AT*`, `remove_AT`, `change_AT_die_ref`, `set_AT_ref_external`), section/assembler output helpers (`dw2_asm_output_*`, `ASM_OUTPUT_LABEL`, `switch_to_section`, `get_section`), line/range labels, and DWARF constants/macros.

It also depends heavily on GCC middle-end and target APIs: language hooks for names, templates, debug types, fixed-point info, arrays and type bias; target hooks for debug registers, address spaces, TLS, constants and delegitimization; RTL predicates and constructors; tree/type predicates; hash tables; vectors; and GGC allocation.

Several functions introduced here are called by later chunks, especially `base_type_die`, `modified_type_die`, `reg_loc_descriptor`, `mem_loc_descriptor`, line/range emission helpers, and pubname/type helpers.

## Risks and Edge Cases

- Marking discipline is fragile: `die_mark` drives local/external reference decisions, type-unit copy traversal, and pubname assertions. Missing `unmark_dies` or marking a copied ancestor incorrectly can change emitted reference forms or assert.
- Abbrev optimization mutates `die_abbrev` values and may convert attributes to implicit-const forms. It relies on exact agreement between `value_format`, `size_of_die`, and `output_die_abbrevs`; any new attribute class or form must update all three.
- `output_loc_list` and `output_rnglists` contain many version/split/assembler/section combinations. Incorrect index assignment or base-address reuse can produce malformed DWARF 5 offset tables or invalid list entries.
- `skip_loc_list_entry` silently drops empty ranges and too-large pre-DWARF-5 expressions, so upstream callers must tolerate missing locations.
- `output_file_names` uses a heuristic for directory-table compression and stack-allocated arrays sized by emitted file count; assumptions about `emitted_number` density are asserted.
- Type DIE recursion must equate recursive types before recursing into item types; moving that ordering can reintroduce infinite recursion for self-referential types.
- BTF annotation sharing depends on structural hash chains; hash collisions are guarded by equality checks, but reuse assumes immutable attribute strings/chains.
- Long-double-as-`_Float128` handling is target-mode-sensitive and creates artificial typedefs; target mode changes could alter debug type identity.
- RTL expression lowering is conservative and returns `NULL` for many valid-looking expressions when strict DWARF, DWARF version, mode size, TLS, external symbols, constant-pool state, or target hooks make output unsafe. Callers must preserve fallback behavior.
- The visible part of `mem_loc_descriptor` includes recursive lowering and destructive list concatenation in helper paths; shared descriptor reuse would be unsafe unless explicitly cloned.

## Unresolved Cross-Chunk References

- The chunk begins after the start of a helper that clones partial DIE trees; the function name/signature and initial setup are in the previous chunk.
- Definitions of most DWARF data structures, global variables, macros, and low-level add/get/output helpers are outside this chunk and must be read from earlier ranges.
- `break_out_comdat_types`, `remove_child_or_replace_with_skeleton`, and the broader type-unit construction pipeline are referenced conceptually by comments and helper names but not visible here.
- `output_pubtables`, `output_aranges`, `output_ranges`, `output_rnglists`, `output_line_info`, and unit emission helpers are likely orchestrated by later final-output code outside this chunk.
- `mem_loc_descriptor` is incomplete in this range; unsupported RTL cases, final post-processing, wrapping with `DW_OP_stack_value` or initialization markers, and its exact return path continue after line 17248.
- Higher-level callers such as `loc_descriptor`, `loc_descriptor_from_tree`, variable location list builders, and declaration DIE generation are referenced but not fully visible in this chunk.


### chunk_dfa2ae5499c8_0003 lines 17249-25531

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


### chunk_b91e4c87b0fc_0004 lines 25532-33933

# Chunk Research: chunk_b91e4c87b0fc_0004

Source: `sources/gcc/gcc/dwarf2out.cc`
Line range: 25532-33933

## Scope Notes

This chunk starts in the tail of a preceding subprogram/scope emission routine, then covers a large contiguous part of GCC's DWARF backend. The visible code builds DIEs for members, types, namespaces, declarations, blocks, line tables, macro tables, location lists, address/string tables, pruning, final DWARF output, early LTO/debug finish, and the beginning of process-wide DWARF state reset.

## APIs And Entry Points

- DIE construction helpers:
  - `gen_field_die` emits `DW_TAG_member` DIEs, including name/source/type, bit-field attributes, alignment, data-member location, accessibility, artificial marker, anonymous aggregate `DW_AT_export_symbols`, and decl-to-DIE mapping.
  - `gen_ptr_to_mbr_type_die` emits `DW_TAG_ptr_to_member_type` for pointer-to-member types, with containing type, member target type, alignment, and `DW_AT_use_location` for data-member pointers.
  - `gen_compile_unit_die` creates a `DW_TAG_compile_unit`, adds filename/comp_dir/producer/language attributes, merges LTO translation-unit languages, and emits DWARF 5 `DW_AT_language_name`/`DW_AT_language_version` extensions when allowed.
  - `gen_inheritance_die`, `gen_member_die`, `gen_struct_or_union_type_die`, `gen_subroutine_type_die`, `gen_typedef_die`, `gen_tagged_type_die`, `gen_type_die_with_usage`, and `gen_type_die` form the main type-DIE generation path.
  - `gen_namespace_die`, `gen_namelist_decl`, and `gen_decl_die` dispatch declaration DIE emission by GCC tree code.

- Variant-part support:
  - `is_variant_part`, `analyze_discr_in_predicate`, `get_discr_value`, `analyze_variants_discr`, and `gen_variant_part` recognize Ada-like variant parts represented as `QUAL_UNION_TYPE` fields and emit `DW_TAG_variant_part`/`DW_TAG_variant` with optional discriminant references and discriminant value/list attributes.

- Scope and declaration traversal:
  - `gen_block_die`, `process_scope_var`, and `decls_for_scope` walk `BLOCK` trees, handle lexical blocks and inlined subroutine blocks, and emit variables/types/functions in scope.
  - `is_redundant_typedef`, `is_naming_typedef_decl`, `lookup_context_die`, `get_context_die`, `force_decl_die`, `force_type_die`, `setup_namespace_context`, and `declare_in_namespace` support context lookup and forced declaration/type materialization.

- Public debug hooks and phase hooks:
  - `dwarf2out_early_global_decl`, `dwarf2out_late_global_decl`, `dwarf2out_type_decl`, `dwarf2out_decl`, `dwarf2out_function_decl`, `dwarf2out_begin_block`, `dwarf2out_end_block`, `dwarf2out_var_location`, `dwarf2out_inline_entry`, `dwarf2out_size_function`, `dwarf2out_begin_function`, `dwarf2out_end_function`, `dwarf2out_source_line`, `dwarf2out_start_source_file`, `dwarf2out_end_source_file`, `dwarf2out_define`, `dwarf2out_undef`, `dwarf2out_assembly_start`, `dwarf2out_finish`, `dwarf2out_early_finish`, and `dwarf2out_cc_finalize` are the externally meaningful lifecycle-style routines in this range.

- Output-table helpers:
  - File table: `dwarf_file_hasher::{equal,hash}`, `lookup_filename`, `maybe_emit_file`.
  - Generic/template queues: `append_entry_to_tmpl_value_parm_die_table`, `schedule_generic_params_dies_gen`, `gen_remaining_tmpl_value_param_die_attribute`, `gen_scheduled_generic_parms_dies`.
  - Macro info: `macinfo_entry_hasher`, `output_macinfo_op`, `optimize_macinfo_range`, `save_macinfo_strings`, `output_macinfo`.
  - Section setup: `init_sections_and_labels`, `dwarf2out_init`.
  - String/address tables: `index_string`, `output_index_string_offset`, `output_index_string`, `count_index_strings`, `output_indirect_string`, `output_indirect_strings`, `output_addr_table_entry`, `count_index_addrs`, `output_addr_table`.

- Cleanup, pruning, and optimization:
  - Unused DIE pruning uses `verify_marks_clear`, `prune_unmark_dies`, `prune_unused_types_walk_loc_descr`, `prune_unused_types_walk_attribs`, `prune_unused_types_mark_generic_parms_dies`, `prune_unused_types_mark`, `prune_unused_types_walk_local_classes`, `prune_unused_types_walk`, `prune_unused_types_update_strings`, `mark_removed`, `prune_unused_types_prune`, and `prune_unused_types`.
  - Address/location resolution uses `mark_base_types`, `move_marked_base_types`, `resolve_one_addr`, `string_cst_pool_decl`, `optimize_one_addr_into_implicit_ptr`, `resolve_addr_in_expr`, `optimize_location_into_implicit_ptr`, `non_dwarf_expression`, `copy_deref_exprloc`, `optimize_string_length`, and `resolve_addr`.
  - Location-list sharing/indexing uses `hash_loc_operands`, `hash_locs`, `hash_loc_list`, `compare_loc_operands`, `compare_locs`, `loc_list_hasher`, `optimize_location_lists_1`, `index_location_lists`, and `optimize_location_lists`.
  - Limbo/finalization helpers include `flush_limbo_die_list`, `reset_dies`, and `adjust_name_comp_dir`.
  - `DW_OP_GNU_variable_value` late resolution uses `variable_value_hasher`, `resolve_variable_value_in_expr`, `resolve_variable_value`, `resolve_variable_values`, `note_variable_value_in_expr`, and `note_variable_value`.

## Control Flow

- Type emission generally flows from `gen_type_die` to `gen_type_die_with_usage`, which canonicalizes typedef variants, naming typedefs, language debug types, main variants, hidden array descriptors, and already-written variable-length types before dispatching by `TREE_CODE`.
- Tagged types flow through `gen_tagged_type_die`; enum types delegate to enumeration emission outside this chunk, while record/union/qualified-union types flow into `gen_struct_or_union_type_die`.
- Struct/union emission checks `TREE_ASM_WRITTEN`, completeness, namespace declaration context, `should_emit_struct_debug`, and nested type placement. Complete types are marked written before member recursion to prevent recursive type loops.
- Member emission first emits base-class inheritance DIEs in early DWARF, then iterates `TYPE_FIELDS`. Existing member DIEs may be spliced or reparented. Variant parts route into `gen_variant_part` unless GNAT encodings suppress that DWARF form. Inline static data members get an immediate out-of-class variable DIE with `DW_AT_specification`.
- Declaration emission is centralized in `gen_decl_die`, dispatching by `TREE_CODE`:
  - Functions may trigger abstract-function emission for clones or possibly inlined functions, then ensure return/member/context type DIEs and namespace declarations before `gen_subprogram_die`.
  - Variables/results/parms ensure type DIEs during early DWARF or VLA late handling, then emit variable/formal-parameter DIEs.
  - Fields require a `vlr_context`, emit member type DIEs, then field DIEs.
  - Namespaces, imports, namelists, labels, typedefs, and language-specific constants have specialized paths.
- Block emission decides whether to create a lexical/inlined block DIE based on inlining, existing early DIEs, `TREE_USED`, nonlocalized vars, debug level, and `dwarf2out_ignore_block`; otherwise it recurses directly into declarations/subblocks.
- Early global emission wraps generation in `set_early_dwarf`, temporarily marks cgraph global info ready, handles nested function parents and abstract origins first, and avoids duplicated DIE definitions.
- Late global emission mainly fills variable location or const-value attributes; in LTO it may generate missing global variable DIEs late if no early DIE exists.
- Function/line/location hooks maintain per-function call-site counts, line-info table selection, location view reset state, and first-function `.Ltext0` range hazards.
- `dwarf2out_finish` is the full final-output pipeline: flush limbo DIEs, verify, finish template value parms, optionally reset early LTO/fat-object DIE state, resolve addresses, move base types, initialize output sections, add sibling attrs, set split-DWARF skeleton CU if needed, add CU ranges/line/macro attrs, index and optimize loc/range/address/string tables, output CUs/type units/abbrevs/loclists/pubtables/aranges/ranges/macros/line/string sections, then reset line-view temporary state.
- `dwarf2out_early_finish` finalizes early debug: sets producer/file/comp-dir, retries incomplete types, emits scheduled generic params/template values, flushes limbo, resolves deferred linkage names, prunes unused debug types, optionally breaks out COMDAT type units, notes unresolved `DW_OP_GNU_variable_value`, emits CTF/BTF/CodeView early data, and if generating LTO/offload debug sections outputs a location-free early DWARF variant.

## State And Data Structures

- Global/phase state used or mutated here includes `producer_string`, `early_dwarf`, `early_dwarf_finished`, `main_translation_unit`, `in_first_function_p`, `maybe_at_text_label_p`, `first_loclabel_num_not_at_text_label`, `init_sections_and_labels_generation`, `call_site_count`, `tail_call_site_count`, `call_arg_locations`, `call_arg_loc_last`, `last_var_location_insn`, `cached_next_real_insn`, and `cur_line_info_table`.
- DIE maps and lists include `decl_die_table`, `decl_loc_table`, `cached_dw_loc_list_table`, `limbo_die_list`, `cu_die_list`, `comdat_type_list`, `incomplete_types`, `pubname_table`, `pubtype_table`, `base_types`, `tmpl_value_parm_die_table`, and `generic_type_instances`.
- Output sections and labels are assigned by `init_sections_and_labels`, covering regular, split-DWARF, early-LTO, `.dwo`, skeleton, macro, line, ranges/rnglists, loc/loclists, addr, str, line_str, pubnames/pubtypes, frame, and abbrev sections.
- File and line state is held by `file_table`, `last_emitted_file`, `dw_line_info_table`, `text_section_line_info`, `cold_text_section_line_info`, `separate_line_info`, and per-table fields such as file/line/column/discriminator/is_stmt/view/symviews/end_label.
- Macro state uses `macinfo_table`, `macinfo_label_base`, `macinfo_entry` records, optional COMDAT grouping via `macinfo_hash_type`, and string-table pre-saving via `save_macinfo_strings`.
- Location state uses `var_loc_list`, `dw_loc_descr_ref`, `dw_loc_list_ref`, address-table entries, loclist view symbols, `have_location_lists`, `loc_list_idx`, `zero_view_p`, and location-list hashing/sharing tables.
- `dwarf2out_cc_finalize` begins resetting many of these globals so the compiler can run again in-process; this chunk ends before the reset routine completes.

## Dependencies

- GCC tree APIs and macros: `TREE_CODE`, `TREE_TYPE`, `TYPE_*`, `DECL_*`, `BLOCK_*`, `BINFO_*`, `TRANSLATION_UNIT_LANGUAGE`, `FOR_EACH_VEC_*`, `VAR_P`, `TYPE_P`, `DECL_P`, `COMPLETE_TYPE_P`, and many language/tree predicates.
- DWARF constants and DIE/attribute helpers: `DW_TAG_*`, `DW_AT_*`, `DW_LANG_*`, `DW_OP_*`, `new_die`, `add_AT_*`, `get_AT`, `remove_AT`, `lookup_*_die`, `equate_*_number_to_die`, `add_type_attribute`, `modified_type_die`, `scope_die_for`, `comp_unit_die`, and output routines such as `output_comp_unit`, `output_abbrev_section`, `output_location_lists`, `output_line_info`, `output_ranges`, `output_rnglists`, and `output_pubtables`.
- Language hooks: `lang_hooks.name`, `lang_hooks.types.get_debug_type`, `lang_hooks.types.get_array_descr_info`, `lang_hooks.types.type_dwarf_attribute`, `lang_hooks.decls.decl_dwarf_attribute`, and `lang_hooks.dwarf_name`.
- Target/assembler hooks and sections: `targetm.asm_out.*`, `switch_to_section`, `get_section`, `ASM_OUTPUT_*`, `ASM_GENERATE_INTERNAL_LABEL`, `output_asm_line_debug_info`, `.loc` support macros, split-DWARF and XCOFF conditionals, and CodeView hooks under `CODEVIEW_DEBUGGING_INFO`.
- RTL/cgraph/varpool dependencies: `rtx`, `rtx_insn`, `CALL_P`, `NOTE_P`, `REG_CALL_ARG_LOCATION`, `SYMBOL_REF_DECL`, `varpool_node`, `cgraph_node`, `FOR_EACH_FUNCTION`, and final instruction scanning utilities.
- Hashing and allocation: GCC `hash_table`, `hash_map`, GGC allocation, `vec`, MD5 routines, `inchash::hash`, and string interning via indirect string nodes.
- External helpers outside this chunk include many key routines: `gen_subprogram_die`, `gen_type_die_for_member`, `gen_array_type_die`, `gen_enumeration_type_die`, `add_data_member_location_attribute`, `loc_descriptor_from_tree`, `loc_list_from_tree`, `break_out_comdat_types`, `copy_decls_for_unworthy_types`, `retry_incomplete_types`, `premark_types_used_by_global_vars`, `premark_used_variables`, `optimize_external_refs`-related behavior, CTF/BTF functions, CodeView functions, and numerous output helpers.

## Risks And Edge Cases

- Recursive type graphs are managed by setting `TREE_ASM_WRITTEN` before member recursion. Incorrect ordering could cause infinite recursion or incomplete type DIEs.
- Variant-part analysis is deliberately conservative and aborts all discriminant output on unsupported predicates, inconsistent discriminant fields, non-native integer constants, or missing discriminant DIEs.
- `gen_variant_part` allocates discriminant-list arrays with `xcalloc` and frees with `free`; abort paths free and null out the array. Any caller changes must preserve that ownership.
- Inline static data member handling is sensitive to DWARF version and redundant C++17 redeclarations; wrong reparenting can duplicate or mis-specify class members.
- Namespace emission intentionally emits namespace declarations separately from CU-scope definitions for debugger compatibility; changing this can affect `DW_AT_specification` relationships.
- Local typedef and local static duplicate suppression in `process_scope_var` prevents DIEs that would be pruned later. Bypassing it could create duplicate or orphan DIEs.
- Late DWARF and LTO paths avoid generating stray type DIEs after early output. Several comments warn that creating new DIEs late in LTO can break later external reference optimization.
- Location labels around the first function can alias `.Ltext0`; `find_empty_loc_ranges_at_text_label` forces absolute ranges to avoid `0..0` loclist terminators.
- `resolve_addr` removes location attributes when referenced symbols or strings were not emitted in the current CU. It sometimes substitutes `DW_OP_implicit_pointer` or const values, but only under DWARF-version and strictness constraints.
- `DW_OP_GNU_variable_value` resolution can mutate exprlocs into loclists or create DIEs in LTO/offload early output; this is explicitly described as a hack and may need undo support for fat LTO objects.
- Macro COMDAT optimization mutates `macinfo_table` entries in two passes and relies on stable string indexing/traversal order. Expanding the string hash table at the wrong time is called out as unsafe.
- String and address table indexing relies on no-resize traversals after all references are collected; inserting later can destabilize indexes.
- `prune_unused_types` uses `die_mark` values with multiple meanings: unmarked, marked, and children-walked. New passes must clear marks consistently or pruning and string refcounts can go wrong.
- `dwarf2out_finish` and `dwarf2out_early_finish` share similar output logic but are not fully factored; drift between the two flows is a maintenance risk.
- The chunk ends mid-`dwarf2out_cc_finalize`, so the full reset set is not visible here; conclusions about complete cleanup require the next chunk.

## Unresolved Cross-Chunk References

- The opening lines continue from a prior routine that handles inlined function scope recursion and calls `decls_for_scope`/`gen_block_die`; the function name and setup are outside this chunk.
- Definitions for core DIE/attribute/output helpers (`new_die`, `add_*`, `lookup_*`, `output_*`, `modified_type_die`, `gen_subprogram_die`, `gen_array_type_die`, `gen_enumeration_type_die`, etc.) are outside this range.
- Definitions for many globals reset or used here (`debug_*_section`, `comp_unit_die`, `fde_vec`, `ranges_table`, `addr_index_table`, `variable_value_hash`, `btf_tag_htab`, and more) are outside this range.
- Complete `dwarf2out_cc_finalize` behavior continues after line 33933.
- The final per-file merged narrative should connect this chunk with earlier chunks covering DIE data structures/basic emission and later chunks covering the rest of finalization/debug hooks table registration.


### chunk_c623797a4db7_0005 lines 33934-33961

# Chunk Research: chunk_c623797a4db7_0005

Source path: `sources/gcc/gcc/dwarf2out.cc`
Line range: 33934-33961

## Scope

This chunk is the final portion of `dwarf2out_cc_finalize(void)`, a reset hook used when the compiler can be rerun in the same process. The visible code clears DWARF line-table, public-name/type, macro, range, location-list, template/generic-type, frame-base, producer-string, and generation-counter state, then closes the function and includes the generated GTY header `gt-dwarf2out.h`.

## APIs

- `dwarf2out_cc_finalize(void)` is the enclosing public cleanup API visible from the surrounding lines. This chunk contains only direct state reset operations, with no branching and no return value.
- `base_types.release()` releases the `base_types` vector/storage before the next compiler run.
- `XDELETEVEC(producer_string)` frees the heap buffer used for the DW_AT_producer string; the following assignment sets the pointer to `NULL`.
- `#include "gt-dwarf2out.h"` pulls in GCC garbage-collection metadata generated for GTY-marked state in this translation unit. Its placement after the function is normal for GCC source files using GTY annotations.

## Control Flow

Execution is linear:

1. Clear the current and per-section line-info table pointers.
2. Clear emission flags and vectors for pubnames, pubtypes, macro info, ranges, and range-label mappings.
3. Reset counters and state flags for DWARF v5 range lists, location lists, labels, file emission, and frame-base offset tracking.
4. Clear template value parameter and generic type instance caches.
5. Release `base_types`, free `producer_string`, reset producer output counters, and leave the function.

No local validation is performed in this chunk. The correctness assumption is that callers invoke this after debug output is finished, when these global objects are no longer needed.

## State Reset Here

- Line-table state: `cur_line_info_table`, `text_section_line_info`, `cold_text_section_line_info`, `separate_line_info`.
- Emission/public-name state: `info_section_emitted`, `pubname_table`, `pubtype_table`.
- Macro and range state: `macinfo_table`, `ranges_table`, `ranges_by_label`, `rnglist_idx`.
- Location-label state: `have_location_lists`, `loclabel_num`, `poc_label_num`, `last_emitted_file`, `label_num`.
- Type/template caches: `tmpl_value_parm_die_table`, `generic_type_instances`, `base_types`.
- Frame-base state: `frame_pointer_fb_offset`, `frame_pointer_fb_offset_valid`.
- Producer-string and generation counters: `producer_string`, `output_line_info_generation`, `init_sections_and_labels_generation`.

## Dependencies

- These globals are declared earlier in `dwarf2out.cc`, many with `GTY(())`, and are used by line-table emission, pubnames/pubtypes emission, macro info, range-list output, location-list generation, template parameter DIE completion, generic type handling, and producer-string generation.
- Several values reset here are initialized or populated by earlier setup/emission paths, including `dwarf2out_assembly_start`, `init_sections_and_labels`, `output_line_info`, `dwarf2out_finish`, and `dwarf2out_early_finish`.
- `gt-dwarf2out.h` depends on the GTY declarations in this file and is required for GCC's generated garbage-collection support.

## Risks

- Most pointer members are nulled without explicit deallocation in this chunk. For GTY-managed vectors and tables this is expected, but non-GTY ownership must have been handled elsewhere. The visible explicit cleanup covers only `base_types` and `producer_string`.
- Resetting counters such as `rnglist_idx`, `loclabel_num`, `poc_label_num`, `label_num`, `output_line_info_generation`, and `init_sections_and_labels_generation` is required for deterministic labels in a later same-process compiler run. Missing a related counter in another chunk could cause duplicate or stale assembler labels.
- `frame_pointer_fb_offset_valid` is cleared with the offset, preventing later code from trusting a stale frame-base adjustment. Any future field paired with a validity flag should follow this pattern.
- Because `info_section_emitted` is reset to `false`, any late code that tried to emit pubnames/ranges after finalization would silently observe a clean state rather than the just-finished unit.

## Unresolved Cross-Chunk References

- The beginning of `dwarf2out_cc_finalize` immediately before this chunk resets many additional globals; this chunk should be read as the tail of that broader reset list.
- Initialization counterparts are outside this chunk, especially allocation of `pubname_table`, `pubtype_table`, `macinfo_table`, line-info tables, and section labels.
- Ownership details for nulled GTY vectors and hash-like globals are not fully visible here; confirming memory lifetime requires the declarations and GCC GC/finalization conventions in earlier chunks.
- The generated contents of `gt-dwarf2out.h` are not visible in this source range, so this chunk can only identify the include dependency, not the generated marking/rooting code.

