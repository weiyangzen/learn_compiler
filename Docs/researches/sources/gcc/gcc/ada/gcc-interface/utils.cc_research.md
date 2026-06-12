# Research: sources/gcc/gcc/ada/gcc-interface/utils.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_a7b88ef62d86_0001: lines 1-7705
- chunk_383e6ce537cf_0002: lines 7706-7838

## Synthesized Findings

### chunk_a7b88ef62d86_0001 lines 1-7705

# Chunk Research: chunk_a7b88ef62d86_0001

Source path: `sources/gcc/gcc/ada/gcc-interface/utils.cc`  
Line range: 1-7705

## Scope And Role

This chunk covers almost all of Ada `utils.cc`, the GNAT/GCC bridge utility implementation. It initializes and owns module-level GNAT-to-GCC tree maps, binding-level state, type caches, declaration creation helpers, record/layout helpers, conversion logic, builtin type/attribute tables, and most machine-independent attribute handlers.

The chunk stops at line 7705 inside `handle_zero_call_used_regs_attribute`; the following builtin-function worker and `gnat_install_builtins` tail are outside this chunk.

## APIs And Entry Points

Initialization and node association:

- `init_gnat_utils` and `destroy_gnat_utils` allocate/free `associate_gnat_to_gnu`, `dummy_node_table`, and the packable/padded/sized type hash tables.
- `save_gnu_tree`, `get_gnu_tree`, and `present_gnu_tree` map Ada `Entity_Id` values to GCC `tree` nodes.
- `make_dummy_type`, `get_dummy_type`, `build_dummy_unc_pointer_types`, and `build_dummy_unc_pointer_types_ext` build placeholder record/enumeral/fat/extended pointer types for incomplete or unconstrained Ada entities.

Scope and declaration construction:

- `global_bindings_p`, `gnat_pushlevel`, `set_current_block_context`, `gnat_poplevel`, and `gnat_zaplevel` maintain a stack of `gnat_binding_level` structures and associated GCC `BLOCK` nodes.
- `gnat_pushdecl` computes or defers declaration context, applies source location and warning suppression, queues global/local declarations, and attaches type names/debug typedefs.
- `create_type_stub_decl`, `create_type_decl`, `create_var_decl`, `create_field_decl`, `create_param_decl`, `create_label_decl`, `create_subprog_decl`, `finish_subprog_decl`, `begin_subprog_body`, `end_subprog_body`, and `rest_of_subprog_body_compilation` are the main constructors/finalizers for GCC decl nodes emitted by GNAT.

Type construction and layout:

- `make_aligning_type`, `make_packable_type`, `make_type_from_size`, `maybe_pad_type`, `pad_type_has_rm_size`, `set_reverse_storage_order_on_pad_type`, `relate_alias_sets`, `record_builtin_type`, `finish_character_type`, `finish_fat_pointer_type`, `finish_extended_pointer_type`, and `finish_record_type` manage Ada-specific representation, padding, RM size, mode, alignment, aliasing, and debug representation.
- `add_parallel_type` and `rest_of_record_type_compilation` build extra debug-only parallel record types for variable-size records.
- Helper routines include `merge_sizes`, `fold_bit_position`, `compute_related_constant`, `split_plus`, `copy_type`, `create_index_type`, `create_range_type`, `create_extra_subtype`, `type_has_variable_size`, and `value_factor_p`.

Conversions and expression helpers:

- `convert` is the central checked/ordinary conversion dispatcher for scalar, aggregate, pointer, vector, padded, biased, justified modular, tagged, constrained-array, and unconstrained-array cases.
- `unchecked_convert` implements bitwise conversions with special handling for RM size, reverse storage order, padding to equal sizes, self-referential sizes, vector representative arrays, and constant overflow clearing.
- `convert_to_fat_pointer` and `convert_to_extended_pointer` construct fat/extended access values for constrained arrays, thin pointers, and null pointers.
- `build_template`, `build_unc_object_type`, `build_unc_object_type_from_ptr`, `update_pointer_to`, `convert_to_index_type`, `remove_conversions`, and `maybe_unconstrained_array` support array-bound templates, unconstrained-array object records, pointer retargeting, induction-variable-friendly index conversion, and unwrapping of padded/template objects.

Builtin and attribute support:

- `gnat_type_for_size`, `gnat_type_for_mode`, `gnat_signed_or_unsigned_type_for`, `gnat_types_compatible_p`, `gnat_useless_type_conversion`, `fntype_same_flags_p`, `builtin_decl_for`, `builtin_type_for_size`, `install_builtin_elementary_types`, `def_fn_type`, `install_builtin_function_types`, and `install_builtin_attributes` provide Ada's subset of GCC builtin type/function/attribute infrastructure.
- Visible attribute handlers include `const`, `nothrow`, `expected_throw`, `pure`, `no vops`, `nonnull`, `sentinel`, `noreturn`, `stack_protect`, `no_stack_protector`, `strub`, `noinline`, `noclone`, `no_icf`, `noipa`, `leaf`, `always_inline`, `malloc`, fake handlers for unsupported C-heavy attributes, `type generic`, `flatten`, `used`, `uninitialized`, `cold`, `hot`, `simd`, `target`, `target_clones`, `vector_size`, `vector_type`, and the visible part of `zero_call_used_regs`.

Final/global helpers:

- `tree_code_for_record_type`, `is_double_float_or_array`, `is_double_scalar_or_array`, `type_for_nonaliased_component_p`, `smaller_form_type_p`, `can_materialize_object_renaming_p`, and `gnat_write_global_declarations` provide record-kind selection, alignment predicates, alias/addressability decisions, renaming debug constraints, and final global debug/code emission.

## Control Flow

Module setup is explicit: callers initialize tables with `init_gnat_utils`, translate entities and declarations through helper APIs, then eventually call global emission and teardown. Many routines assert expected GCC tree shapes rather than returning errors, so invalid front-end sequencing typically becomes an internal compiler error.

Declaration flow centers on `gnat_pushdecl`. It first decides whether the declaration belongs to global context, current function context, or a deferred GNAT scope. If the relevant Ada scope has not been translated yet, `add_deferred_decl_context` queues the decl and related types. `process_deferred_decl_context` later walks this queue, computes a GCC context from the GNAT scope, propagates it to decls and type variants, or forces global context at finalization.

Record/type layout flow builds field declarations, runs `layout_type` or consumes explicit representation clauses, then performs a second pass in `finish_record_type` to compute Ada size, GCC size/unit size, alignment, bitfield clearing, nonaddressability, modes, alias layout, and optional debug parallel records. Padding and packable-type helpers may recursively create smaller or better-aligned record/array variants before final layout.

Conversion flow is layered. `convert` first handles exact type, padding, biased input, justified modular input, template-containing records, special constants/constructors/view conversions, fat/extended pointer construction, aggregate/vector variants, tagged upcasts, scalar conversions, pointer conversions, and unconstrained arrays. Cases that are semantically bitwise or representation-sensitive delegate to `unchecked_convert`, which may create temporary record wrappers or padding types to equalize representation before emitting `VIEW_CONVERT_EXPR`.

Builtin flow is partially visible. This chunk builds builtin elementary types, function-type descriptors from `builtin-types.def` and `ada-builtin-types.def`, and attribute list nodes from `builtin-attrs.def`. The actual builtin-function declaration loop begins after this chunk boundary.

Attribute control flow is table-driven through `gnat_internal_attributes`. Most handlers validate node kind, set specific GCC flags, or mark `*no_add_attrs` and emit diagnostics. Some attributes are intentionally delayed and only recorded for later lookup.

## State

Important global/module state visible in this chunk:

- `force_global`, `double_float_alignment`, `double_scalar_alignment`, and `fp_arith_may_widen` expose Ada back-end mode/alignment policy.
- `gnat_std_decls`, `gnat_raise_decls`, and `gnat_raise_decls_ext` store standard and raise helper decls used elsewhere.
- `associate_gnat_to_gnu` and `dummy_node_table` are GC-managed arrays indexed by GNAT node id offset from `First_Node_Id`.
- `signed_and_unsigned_types` and `float_types` cache artificial scalar types by precision/mode.
- `current_binding_level`, `free_binding_level`, `free_block_chain`, `global_context`, `global_decls`, and `builtin_decls` hold lexical/declaration state across translation.
- `packable_type_hash_table`, `pad_type_hash_table`, and `sized_type_hash_table` canonicalize equivalent generated representation types while entries remain GC-marked.
- `deferred_decl_context_queue` is manually `xmalloc`/`free` managed and stores decl context work pending type/scope elaboration.
- `dummy_global`, `c_global_trees`, `builtin_types`, and `built_in_attributes` support final debug emission and builtin installation.

Many functions mutate GCC tree nodes in place: context fields, type names, `TYPE_POINTER_TO`/`TYPE_REFERENCE_TO`, canonical types, alias sets, bitfield flags, debug type links, and declaration flags. Hash canonicalization means pointer identity is a semantic cache key for several generated type families.

## Dependencies

This file depends heavily on GCC middle-end tree APIs and GNAT front-end metadata:

- GCC headers provide `tree`, `BLOCK`, `FUNCTION_DECL`, layout, folding, alias, target, varasm, cgraph, attribute, debug, and builtin machinery.
- Ada headers provide `Entity_Id`, `Node_Id`, `Ekind`, `Nkind`, `Scope`, `Underlying_Type`, `Esize`, `Alignment_Clause`, `Is_*` predicates, `Comes_From_Source`, `Sloc`, `Renamed_Object`, and error/posting helpers.
- Ada/Gigi-specific macros and functions from `ada-tree.h`/`gigi.h` supply flags such as `TYPE_PADDING_P`, `TYPE_FAT_POINTER_P`, `TYPE_CONTAINS_TEMPLATE_P`, `TYPE_RM_SIZE`, `TYPE_BIASED_REPRESENTATION_P`, `TYPE_REPRESENTATIVE_ARRAY`, plus builders like `build_component_ref`, `gnat_build_constructor`, `build_storage_model_load`, and `maybe_padded_object`.
- Target hooks affect assembler names, target attributes, pointer modes, named sections, bitfield layout, weak support, TLS, vector legality, and strub behavior.
- Generated definition files `builtin-types.def`, `ada-builtin-types.def`, and `builtin-attrs.def` are included in this chunk; `ada-builtins.def` and `builtins.def` are referenced just after this range.

## Risks And Edge Cases

- `gnat_pushdecl` and deferred context propagation are order-sensitive. If a GNAT scope never receives a final GNU tree, declarations can remain contextless until forced to global context, affecting debug info and nested-function semantics.
- Type canonicalization relies on equality of selected fields and pointer identity of names/sizes. Missing a distinguishing property in a hash key can merge incompatible representation types; including too much can defeat sharing expected by later conversions.
- `finish_record_type` is high risk because it reconciles Ada representation clauses with GCC layout rules. Bitfield clearing, alignment bumping, `QUAL_UNION_TYPE` handling, variable sizes, reverse storage order, and debug parallel type generation all interact.
- `maybe_pad_type`, `make_packable_type`, and `unchecked_convert` deliberately create wrapper records and view conversions to satisfy GCC size/alignment constraints. Small changes can introduce variable-sized temporaries, invalid static constructors, or miscompiled unchecked conversions.
- Integer conversions with Ada RM size and biased representation do not always match GCC precision/signedness. `type_unsigned_for_rm`, sign/zero extension after unchecked conversion, and the biased add/subtract paths are correctness-critical.
- Unconstrained array conversion depends on exact fat/thin/extended pointer field layout and null-bounds caching. Pointer offset adjustment in thin-pointer conversions is easy to break when object-record layout changes.
- `update_pointer_to` mutates existing pointer/reference types and their variants after dummy types are completed. Canonical type and alias-set preservation are subtle, especially for `may_alias` and structural-equality types.
- Attribute handlers intentionally support only a subset of common C front-end behavior. Fake handling of `format`, `format_arg`, and `hardbool` avoids heavy dependencies but can silently limit builtin checking.
- `gnat_write_global_declarations` emits declarations in a specific order: integral globals, types, other globals, constants, imported functions, and imported decls. Reordering can break debug references to bounds or dynamic types.

## Unresolved Cross-Chunk References

- The chunk ends before the builtin-function worker and installer. `gnat_install_builtins`, `DEF_BUILTIN`, `DEF_ADA_BUILTIN`, `ada-builtins.def`, `builtins.def`, and the final GTY include section are outside this range.
- `handle_zero_call_used_regs_attribute` begins inside this chunk and its visible body appears complete by line 7726, but requested scope stops at line 7705 in the middle of its argument validation loop; later lines must confirm its final diagnostic and return path.
- Many called helpers are declared or implemented in other Ada/GCC files, including `gnat_to_gnu_entity`, `rm_size`, `maybe_padded_object`, `type_is_tagged_or_cw_equivalent`, `build_binary_op`, `build_unary_op`, `gnat_protect_expr`, `maybe_inline_call_in_expr`, `rest_of_decl_compilation`, and front-end query routines from `einfo`/`sinfo`.
- Whole-file builtin behavior cannot be concluded from this chunk alone because builtin function declarations and installation are just beyond the line range.


### chunk_383e6ce537cf_0002 lines 7706-7838

# Chunk Research: chunk_383e6ce537cf_0002

Source path: `sources/gcc/gcc/ada/gcc-interface/utils.cc`
Line range: 7706-7838

## Scope

This chunk closes the Ada front end's `zero_call_used_regs` attribute handler, then defines the builtin function installation path used by `gnat_install_builtins`. It ends with generated GC/type include files for this translation unit.

## APIs And Entry Points

- `handle_zero_call_used_regs_attribute(tree *node, tree name, tree args, int flags, bool *no_add_attrs)` is entered before this chunk, but lines 7706-7737 contain its argument normalization and validation tail. It accepts an Ada `pragma Machine_Attribute` argument that may have been converted from a string into an `IDENTIFIER_NODE`, converts that case back to a `STRING_CST`, verifies the argument is a recognized `zero_call_used_regs` option, reports diagnostics on invalid input, and returns `NULL_TREE`.
- `def_builtin_1(enum built_in_function fncode, const char *name, enum built_in_class fnclass, tree fntype, tree libtype, bool both_p, bool fallback_p, bool nonansi_p, tree fnattrs, bool implicit_p)` is the local worker used by `DEF_BUILTIN` expansion. It conditionally creates one `__builtin_*` declaration and, when requested, the corresponding library-name declaration.
- `install_builtin_functions(void)` expands `ada-builtins.def` followed by GCC's common `builtins.def` through local `DEF_BUILTIN` and `DEF_ADA_BUILTIN` macros, routing each enabled builtin into `def_builtin_1`.
- `gnat_install_builtins(void)` is the exported Ada builtin installation entry point declared in `gigi.h` and called from `ada/gcc-interface/trans.cc`. It initializes builtin elementary types, function types, builtin attributes, common builtin nodes, target-specific builtins, and finally the common/Ada builtin declarations.

## Control Flow

The attribute handler tail first handles the Ada-specific representation mismatch caused by `pragma Machine_Attribute`: if the first argument is an identifier, it mutates `TREE_VALUE(args)` to a newly built string containing the identifier text. It then rejects non-string arguments via `error_at`, sets `*no_add_attrs = true`, and exits. For string arguments, it linearly scans the global `zero_call_used_regs_opts` table until the sentinel entry with `name == NULL`; a match leaves the attribute addable, while a miss emits an "unrecognized" diagnostic and suppresses adding the attribute.

`def_builtin_1` is deliberately defensive. It returns immediately when `builtin_decl_explicit(fncode)` is already installed, preserving earlier setup such as common internal builtins. It also skips declarations with `fntype == error_mark_node`, which can arise from unavailable builtin types initialized in the previous chunk. For declarations it does create, it asserts that any two-name or fallback builtin uses a `__builtin_` name, derives the library name by skipping the `__builtin_` prefix, calls `add_builtin_function`, optionally adds the unprefixed library variant for `both_p`, then registers the explicit builtin with `set_builtin_decl`.

`install_builtin_functions` is macro-driven. Each `DEF_BUILTIN` entry is guarded by `if (NAME && COND)`, maps type and attribute enum values through `builtin_types` and `built_in_attributes`, and invokes `def_builtin_1`. `DEF_ADA_BUILTIN` wraps Ada-only entries as `BUILT_IN_FRONTEND`, `__builtin_`-prefixed, non-fallback, implicit builtins. Inclusion order matters: `ada-builtins.def` is included before `builtins.def` so local Ada definitions can take precedence when `def_builtin_1` sees an already installed builtin code.

`gnat_install_builtins` imposes the required initialization order: types first, attributes next, then `build_common_builtin_nodes`, target-specific `targetm.init_builtins()`, and finally `install_builtin_functions`. This order gives generic middle-end builtins a chance to install specially configured declarations before the generic `builtins.def` pass would otherwise create them.

## State And Data Dependencies

- `TREE_VALUE(args)` may be modified in place when the `zero_call_used_regs` argument was represented as an `IDENTIFIER_NODE`.
- `*no_add_attrs` is the attribute-processing state bit used to suppress attribute attachment after diagnostics.
- `zero_call_used_regs_opts` comes from GCC option infrastructure (`opts.cc`/`opts.h`) and is the authoritative list of accepted spellings for the attribute argument.
- `builtin_types` and `built_in_attributes` are `GTY(())` arrays initialized earlier in `utils.cc` by `install_builtin_function_types` and `install_builtin_attributes`; this chunk assumes those arrays are valid before macro expansion consumes them.
- `flag_isoc94`, `flag_isoc99`, `flag_isoc11`, `flag_isoc23`, and `flag_isoc2y` are static compatibility variables set to zero for conditional expressions in common builtin definitions. They affect which `builtins.def` entries pass their `COND` guards.
- Global GCC builtin state is updated through `add_builtin_function`, `set_builtin_decl`, and target hook `targetm.init_builtins`.
- The final `#include "gt-ada-utils.h"` and `#include "gtype-ada.h"` connect this file's `GTY`-marked state to GCC's generated garbage collection/type metadata.

## External Dependencies

This chunk depends on GCC tree APIs and diagnostics (`TREE_CODE`, `TREE_VALUE`, `build_string`, `STRING_CST`, `TREE_STRING_POINTER`, `DECL_SOURCE_LOCATION`, `error_at`, `NULL_TREE`), builtin registration APIs (`builtin_decl_explicit`, `add_builtin_function`, `set_builtin_decl`, `build_common_builtin_nodes`), target hooks (`targetm.init_builtins`), and macro data files (`ada-builtins.def`, `builtins.def`). It also relies on builtin type and attribute enums/macros defined earlier through `builtin-types.def`, `ada-builtin-types.def`, and `builtin-attrs.def`.

## Risks And Edge Cases

- `def_builtin_1` computes `libname = name + strlen("__builtin_")` unconditionally after only asserting the prefix for `both_p` or `fallback_p`. Entries without the prefix are expected only when neither library variant nor fallback is needed; in those cases the derived pointer is not semantically used except passed as `NULL` fallback. A malformed `builtins.def` entry with `fallback_p` or `both_p` and no prefix would trip the assertion.
- The Ada frontend does not honor C command-line controls such as `-fno-builtin` for the unprefixed `both_p` variants; the comment flags this as intentional or at least known behavior.
- Builtins whose function type is `error_mark_node` are silently skipped. This avoids crashes but can leave a later intrinsic lookup without a builtin declaration if the earlier type layer could not model a required C type.
- `zero_call_used_regs` validation only checks the spelling against the common option table. Semantic compatibility with a target's actual register-clearing implementation is handled outside this chunk.
- The macro inclusion order is subtle. Any future reordering of `ada-builtins.def`, `builtins.def`, or `build_common_builtin_nodes` could change which declaration wins for shared `enum built_in_function` values.

## Unresolved Cross-Chunk References

- The beginning of `handle_zero_call_used_regs_attribute`, including its function-only check and initial `decl`/`id` setup, is in the immediately preceding lines before this chunk.
- `install_builtin_elementary_types`, `install_builtin_function_types`, `install_builtin_attributes`, `builtin_types`, and `built_in_attributes` are defined earlier in the builtin-support section of this same oversized file.
- `builtin_decl_for` and the `builtin_decls` tracking described earlier in the file explain how declarations installed here are later found for Ada intrinsic processing.
- The actual Ada builtin list is in `sources/gcc/gcc/ada/gcc-interface/ada-builtins.def`; the common builtin list and condition macros are in `sources/gcc/gcc/builtins.def` and related GCC definition files.
- `gnat_install_builtins` is invoked from `sources/gcc/gcc/ada/gcc-interface/trans.cc`, outside this chunk, during Ada translation initialization.

