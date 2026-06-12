# Research: sources/gcc/gcc/cp/class.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_da4f3e1a99a9_0001: lines 1-8144
- chunk_913fe4795103_0002: lines 8145-11115

## Synthesized Findings

### chunk_da4f3e1a99a9_0001 lines 1-8144

# Chunk Research: chunk_da4f3e1a99a9_0001

Source path: `sources/gcc/gcc/cp/class.cc`  
Line range: 1-8144

## Scope And Role

This chunk covers the first 8144 lines of GCC C++ front end class processing. It starts with file-level state, declarations, and helper structures, then covers most of the semantic and layout pipeline used when a C++ class definition is completed. The visible code handles base conversions, vtable declaration and override bookkeeping, using-declarations, ABI tag propagation, base/member property checks, implicit special member declaration, physical class layout, constructor/destructor cloning, transaction-memory attribute propagation, literal-type diagnostics, flexible array diagnostics, and the beginning of `finish_struct_1`.

The chunk ends inside `finish_struct_1` after static-member mode completion and just before later finishing work continues. It does not include the full tail of `finish_struct_1`, vtable initializer emission, VTT construction, fixed-type analysis, class stack management, or later externally visible helpers.

## File-Level State And Local Types

Visible global and static state:

- `int class_dump_id`: dump id used by class hierarchy dumping code declared later in this file.
- `int current_class_depth`: number of active nested class scopes.
- `static int current_class_stack_size` and `static class_stack_node_t current_class_stack`: dynamically-sized stack of active class scopes.
- `static GTY(()) tree sizeof_biggest_empty_class`: largest empty-class size seen in the translation unit, used to bound empty-subobject overlap scans.
- `static GTY((deletable)) hash_map<tree, int> *enum_to_min_precision`: cache for minimum enum bit-field precision.

Local structures and typedefs:

- `class_stack_node`: stores class scope name, type, pending access, names used during definition, and hidden depth.
- `vtbl_init_data`: state carrier for vtable initializer construction. This chunk declares and partly uses related helpers, but most initializer construction occurs after the chunk.
- `subobject_offset_fn`: callback type for empty-subobject offset walking.
- `abi_tag_data`: tracks the entity being checked, the subobject source of ABI tags, and missing/inherited tags.
- `find_final_overrider_data`: state for DFS final-overrider search, including the target function, declaring base, candidates, and current DFS path.
- `flexmems_t`: records flexible array or zero-length array findings and the first following non-empty members.

The chunk also declares many static helpers that are implemented later than their prototypes. Several prototypes, especially vtable initializer, VTT, dumping, fixed-type, and thunk-related routines, are only partially represented in this chunk or are implemented after line 8144.

## APIs And Entry Points

Major externally visible functions implemented in this chunk:

- `set_current_access_from_decl(tree)`: maps declaration privacy/protection bits to `current_access_specifier`.
- `build_if_in_charge(tree, tree)`: builds a constructor/destructor in-charge conditional using `current_in_charge_parm`.
- `build_base_path(...)`: converts between derived and base subobjects for object and pointer expressions, including virtual-base offset lookup and null wrapping.
- `convert_to_base(...)` and `convert_to_base_statically(...)`: convenience wrappers for base conversion.
- `is_empty_base_ref(tree)`: identifies empty-base references created by static conversion.
- `build_vfield_ref(tree, tree)`, `build_vtbl_ref(tree, tree)`, and `build_vfn_ref(tree, tree)`: generate tree expressions for vptr, vtable element, and virtual function references.
- `set_linkage_according_to_type(tree, tree)` and `get_vtable_decl(tree, int)`: create or expose vtable declarations.
- `iobj_parm_corresponds_to(...)`, `object_parms_correspond(...)`, and `add_method(...)`: enforce member-function overload/corresponding-object-parameter rules and update `CLASSTYPE_MEMBER_VEC`.
- `declared_access(tree)` and `maybe_push_used_methods(tree)`: support class-scope using-declarations.
- `check_abi_tags(tree)`, `missing_abi_tags(tree)`, and `inherit_targ_abi_tags(tree)`: check or inherit ABI tag attributes.
- `fixup_type_variants(tree)` and `fixup_attribute_variants(tree)`: propagate completed type and attribute state to cv-qualified variants.
- `same_signature_p(const_tree, const_tree)`, `lookup_vfn_in_binfo(tree, tree)`, and `check_for_override(tree, tree)`: compare virtual signatures and mark overriding methods.
- `maybe_add_class_template_decl_list(tree, tree, int)`: records declarations for later class template instantiation.
- Constructor/destructor and special-member helpers: `copy_operator_fn`, `build_cdtor_clones`, `clone_cdtor`, `adjust_clone_args`, `deduce_noexcept_on_destructor`.
- Type property query helpers: `default_ctor_p`, `type_has_user_nondefault_constructor`, `in_class_defaulted_default_constructor`, `user_provided_p`, `type_has_user_provided_constructor`, `type_has_converting_constructor`, `type_has_user_provided_or_explicit_constructor`, `type_has_non_user_provided_default_constructor`, `vbase_has_user_provided_move_assign`, `default_init_uninitialized_part`, `trivial_default_constructor_is_constexpr`, `type_has_constexpr_default_constructor`, `type_has_constexpr_destructor`, `type_has_virtual_destructor`, `type_has_non_deleted_trivial_default_ctor`, `classtype_has_move_assign_or_move_ctor_p`, `classtype_has_non_deleted_move_ctor`, `classtype_has_non_deleted_copy_or_move_ctor`, `classtype_has_depr_implicit_copy`, `classtype_has_op`, `classtype_has_defaulted_op`, `type_build_ctor_call`, `type_build_dtor_call`.
- Diagnostics and class finalization entry points: `explain_non_literal_class(tree)`, `determine_key_method(tree)`, and the beginning of `finish_struct_1(tree)`.

Important static subsystem entry points:

- Vtable creation and mutation: `build_vtable`, `build_primary_vtable`, `build_secondary_vtable`, `make_new_vtable`, `modify_vtable_entry`, `layout_vtable_decl`, `find_final_overrider`, `update_vtable_entry_for_fn`, `dfs_modify_vtables`, `modify_all_vtables`.
- Class validity checks: `check_bases`, `check_methods`, `check_field_decls`, `check_bases_and_members`.
- Layout: `determine_primary_bases`, `record_subobject_offsets`, `layout_conflict_p`, `layout_nonempty_base_or_field`, `layout_empty_base_or_field`, `build_base_field`, `build_base_fields`, `create_vtable_ptr`, `propagate_binfo_offsets`, `layout_virtual_bases`, `end_of_class`, `include_empty_classes`, `layout_class_type`.
- Flexible array checks: `field_nonempty_p`, `find_flexarrays`, `diagnose_invalid_flexarray`, `diagnose_flexarrays`, `check_flexarrays`.

## Base Conversion And Virtual Dispatch Expressions

`build_base_path` is the central conversion engine for object and pointer conversions between a class and a base subobject. It walks the `BINFO_INHERITANCE_CHAIN` to identify the most-derived binfo, first virtual binfo on the path, empty-class participation, and the target offset. It rejects derived-from-virtual-base conversions for `MINUS_EXPR`, preserves cv-qualification, and uses `resolves_to_fixed_type_p` to decide whether virtual-base access can be folded statically.

Control flow in `build_base_path` splits into several important paths:

- If no adjustment is required, it returns the original expression.
- In unevaluated/template contexts, it avoids vtable-dependent computation and emits a simple pointer `NOP_EXPR`.
- For simple non-virtual non-empty base references, it builds nested `COMPONENT_REF`s through `build_simple_base_path` rather than pointer arithmetic.
- For virtual-base access, it loads the vbase offset from the dynamic object's vtable, or from `current_vtt_parm` during base initialization when the vptr cannot be trusted.
- For nullable pointer conversions, it wraps the result in `build_if_nonnull` unless the conversion is a proven no-op.

`build_vfield_ref`, `build_vtbl_ref`, and `build_vfn_ref` build on this conversion machinery. They account for primary-base ownership of the vptr and use `fixed_type_or_null` opportunistically to read a known binfo vtable directly. The `OBJ_TYPE_REF` result in `build_vfn_ref` preserves method-reference information for later devirtualization.

## Member Registration, Using-Declarations, And Object Parameters

`add_method` is the visible member-function insertion gate. It compares a candidate against the current overload set from `CLASSTYPE_MEMBER_VEC`, handles static members, implicit-object members, explicit-object members, conversion operators, templates, constraints, inherited constructors, and C++20/P0848 special member eligibility. It can reject the new method, remove an older method from the overload set, merge inherited constructors, or issue a hard overload conflict.

The explicit-object/implicit-object comparison path is concentrated in `iobj_parm_corresponds_to` and `object_parms_correspond`. These functions encode C++23 object-parameter correspondence rules, including using-declaration context, by-value explicit object parameters, cv/ref-qualifier comparison, and static-member treatment.

Using-declarations are processed in two phases:

- `maybe_push_used_methods` injects non-constructor overloaded functions during member declaration so overload resolution inside the class body can see them.
- `handle_using_decl`, run after implicit-member generation in `check_bases_and_members`, checks non-function and using-enum cases, emits debug info, diagnoses conflicts with local members, clones imported enumerators for C++20 using-enum, or updates access with `alter_access`.

## ABI Tag Handling

ABI tag propagation uses `IDENTIFIER_MARKED` as a temporary mark set to avoid duplicate warnings or inherited tags. `mark_or_check_tags`, `mark_abi_tags`, `find_abi_tags_r`, and `mark_abi_tags_r` walk declaration/type contexts, template arguments, function parameter types, and return or variable types.

`check_abi_tags` has two modes:

- For class types, it warns when public ABI-visible bases or member types carry tags that the current type lacks.
- For variable/function declarations, it returns or installs missing `abi_tag` attributes when those tags appear in type portions not represented in the mangled name.

`inherit_targ_abi_tags` specifically adds ABI tags from class template arguments to a class type's attributes, marking tags inherited from template arguments as not mangled when appropriate.

## Base And Member Semantic Checks

`check_bases` scans direct bases, checks final-base misuse, propagates literalness, copy/assignment constness restrictions, nearly-empty state, construction/destruction/copy/move complexity, polymorphism, empty-class containment, default-construction complexity, reference/readonly initialization requirements, mutable state, standard-layout/POD-related flags, transactional-memory attributes, and ABI tag requirements.

`check_methods` scans member functions for overrides, pure virtual misuse, virtual/polymorphic marking, transaction-safe-dynamic validity, prospective destructor selection, and user-provided special-member complexity flags. It prunes ambiguous destructor overloads for recovery.

`check_field_decls` scans `TYPE_FIELDS` and handles:

- access-declaration collection;
- invalid function/method data-member types;
- union restrictions, especially pre-C++11 restrictions;
- literal-type propagation;
- standard-layout and aggregate access constraints;
- reference and const field initialization requirements;
- packed-field decisions;
- empty and potentially-overlapping member handling;
- Effective C++ pointer-member warnings;
- mutable-field diagnostics;
- layout-POD and standard-layout propagation;
- bit-field width/type validation through `check_bitfield_decl`;
- class-member special-member propagation through `check_field_decl`;
- NSDMI effects on aggregate/POD/trivial default construction;
- anonymous aggregate access fixups through `finish_struct_anon`.

`check_bases_and_members` orchestrates the semantic pass before physical layout. It calls `check_bases`, deduces destructor `noexcept`, calls `check_methods`, scans fields, updates aggregate/POD/standard-layout/triviality/construction flags, warns about non-virtual destructors and uninitialized const/reference members, declares implicit special members, late-checks defaulted functions, finalizes literal-type state, clones constructors/destructors, processes using-declarations, computes array-cookie need, and propagates class hot/cold attributes.

## Implicit Special Members And Ctor/Dtor Cloning

`add_implicitly_declared_members` sets lazy destructor, default constructor, copy constructor, copy assignment, and eligible move constructor/assignment flags. It declares virtual assignment/destructor functions eagerly when they may override virtual functions in bases. It also synthesizes an implicit `operator==` when a defaulted three-way comparison exists and handles inherited constructors from constructor using-declarations.

Constructor/destructor cloning is split across `copy_fndecl_with_name`, `build_clone`, `build_cdtor_clones`, `clone_cdtor`, `adjust_clone_args`, and `clone_constructors_and_destructors`. Constructors receive complete and base variants; destructors receive complete and base variants plus a deleting variant when virtual. Clones adjust in-charge and VTT parameters, inherited-constructor parameter omission, constraints, abstract origin, RTL, and method-vector insertion. The original maybe-in-charge declaration becomes abstract and unemitted.

## Vtable And Override Control Flow

Primary and secondary vtable construction starts with `get_vtable_decl`, `build_primary_vtable`, and `build_secondary_vtable`. Primary vtables can be initialized from a primary base approximation; secondary vtables copy the original virtual list and clear `BINFO_VTABLE` because secondary tables are later laid out in the same group as the primary table.

Override update flow:

1. `check_for_override` marks declarations that override a base virtual and validates `override`, `final`, pure virtual, and contract restrictions.
2. `modify_all_vtables` walks the binfo graph with `dfs_modify_vtables`.
3. `dfs_modify_vtables` creates new vtables for relevant bases and iterates their virtual slots.
4. `update_vtable_entry_for_fn` finds the nearest defining primary base, computes the unique final overrider with `find_final_overrider`, builds covariant thunks when return adjustment is needed, computes `this` adjustment or vcall-index indirection, and updates the `BINFO_VIRTUALS` node with `modify_vtable_entry`.
5. `modify_all_vtables` returns virtual functions newly introduced by the class or overriding secondary-base slots that must be appended to the primary vtable.

`find_final_overrider` is path-sensitive: it DFS-walks all paths to the declaring base and treats multiple incomparable candidates as an error. This is necessary for virtual inheritance cases where ambiguous final overriders make the program ill-formed.

## Class Layout

The layout machinery combines ABI rules, C++ object model rules, and target record layout services.

Primary-base selection in `determine_primary_bases` marks inherited primary bases, stolen virtual primaries, lost primaries, and `CLASSTYPE_PRIMARY_BINFO`. If a primary base is chosen, the derived type inherits its `TYPE_VFIELD`, primary `BINFO_VTABLE`, and `BINFO_VIRTUALS` approximation.

Empty-subobject placement uses a `splay_tree` from byte offsets to lists of empty-class types:

- `record_subobject_offset` records empty classes at offsets.
- `check_subobject_offset` rejects same-type empty subobjects at the same address and includes ABI-version-sensitive cv-similar handling.
- `walk_subobject_offsets` recursively visits class bases, virtual bases where allowed, fields, and arrays.
- `layout_conflict_p` stops placement if a candidate would overlap an incompatible empty subobject.

Physical placement:

- `layout_nonempty_base_or_field` calls `place_field`, checks empty-subobject conflicts, backs out and retries with extra alignment when necessary, warns for ABI changes in `nullptr_t` alignment, and propagates binfo offsets.
- `layout_empty_base_or_field` tries offset zero first, then advances from end-of-class by alignment until conflict-free. It also records user alignment and updates either `BINFO_OFFSET` or field offset.
- `build_base_field_1` creates artificial `FIELD_DECL`s representing base subobjects using `CLASSTYPE_AS_BASE`.
- `build_base_fields` lays out the primary base first, then remaining non-virtual direct bases.
- `layout_virtual_bases` appends artificial fields for non-primary virtual bases in inheritance-graph order.

`layout_class_type` is the main physical layout pass. It resets record layout, determines primary bases, creates a vptr field if needed, lays out non-virtual bases, lays out fields including wide bit-field padding and `[[no_unique_address]]` potentially-overlapping fields, creates a distinct `CLASSTYPE_AS_BASE` type when needed, lays out virtual bases, includes off-end empty classes, finalizes the record layout, checks oversized classes, warns about inaccessible ambiguous bases, restores base-field types, updates `sizeof_biggest_empty_class`, and returns accumulated declared virtual functions through `virtuals_p`.

`end_of_class` computes three related ending offsets: non-virtual size, virtual-base-inclusive size before final rounding, and the greater of non-virtual size and data size for potentially-overlapping fields. `check_non_pod_aggregate` uses this to warn about ABI layout changes for C++14/C++20 aggregate/POD rule changes.

## Flexible Array And Zero-Length Array Diagnostics

The visible flexible-array subsystem checks C and GNU extension rules after final layout. `find_flexarrays` searches bases, virtual bases, nested anonymous aggregates, non-anonymous nested structs/unions, flexible array members, and zero-length arrays while tracking whether a later non-empty member follows. `check_flexarrays` handles primary-base-first ordering, virtual-base-once traversal, anonymous aggregate avoidance, and final diagnostics through `diagnose_flexarrays`.

Diagnostics distinguish:

- flexible array members not at the end;
- flexible array members in otherwise empty classes;
- zero-size arrays not at the end;
- zero-size arrays in otherwise empty classes;
- strictly invalid uses of structs containing flexible arrays when nested in another struct.

## `finish_struct_1` Pipeline Visible In This Chunk

The beginning of `finish_struct_1` performs class completion:

1. Rejects redefinition and pops the class scope on error.
2. Warns if the type previously failed completion in SFINAE context.
3. Clears stale layout state from prior forward layout.
4. Initializes optimistic class flags: empty, nearly-empty, no contained empty class, literal.
5. Runs `check_bases_and_members`.
6. Determines or defers the key method for polymorphic classes and records keyed classes when the vtable may need emission in this translation unit.
7. Calls `layout_class_type`, making `COMPLETE_TYPE_P` true.
8. Installs class bindings and runs flexible array checks.
9. Calls `modify_all_vtables`, creates primary vtables when needed, checks ABI tags on new virtual functions, appends new virtuals, and assigns integer `DECL_VINDEX` values.
10. Validates trivial ABI, finalizes struct bits and type variants, propagates transactional-memory attributes, and handles OpenMP declare-simd methods.
11. Clears `DECL_IN_AGGR_P` for member functions, late-checks defaulted comparisons, and sets static member modes for static members whose type is the class being completed.

The next statement after the chunk boundary begins visibility checking and later class-completion tasks outside this chunk.

## Dependencies

This chunk depends heavily on GCC C++ front-end tree infrastructure from the included headers:

- `cp-tree.h` supplies most class/type/function macros and helpers such as `CLASSTYPE_*`, `TYPE_*`, `DECL_*`, `BINFO_*`, overload iterators, special-function kinds, access nodes, and template processing state.
- `tree`, `vec`, `hash_map`, `hash_set`, `splay_tree`, `record_layout_info`, and GC annotations come from GCC core infrastructure.
- Layout calls such as `start_record_layout`, `place_field`, `finish_record_layout`, `layout_type`, `layout_decl`, and `compute_record_mode` are middle-end/storage-layout services.
- Name lookup and overload helpers include `lookup_base`, `lookup_member`, `lookup_fnfields`, `get_class_binding`, `push_class_level_binding`, `look_for_overrides`, `look_for_overrides_here`, `locate_ctor`, and overload iterator APIs.
- Diagnostic and language-mode behavior depends on global flags such as `cxx_dialect`, `warn_abi_tag`, `warn_nonvdtor`, `warn_overloaded_virtual`, `warn_ctor_dtor_privacy`, `warn_uninitialized`, `warn_ecpp`, `warn_abi`, `flag_tm`, `flag_openmp`, `flag_openmp_simd`, `processing_template_decl`, `in_template_context`, and `cp_unevaluated_operand`.
- ABI behavior depends on `abi_version_at_least`, `abi_version_crosses`, `TARGET_VTABLE_USES_DESCRIPTORS`, `TARGET_VTABLE_ENTRY_ALIGN`, and target hooks such as `targetm.cxx.key_method_may_be_inline`.
- Sanitizer and OpenMP hooks appear through `cp_ubsan_maybe_instrument_cast_to_vbase`, `sanitize_flags_p`, and `finish_omp_declare_simd_methods`.
- Vtable/VTT/thunk helpers declared here but completed later include `build_vtbl_initializer`, `finish_vtbls`, `build_vtt`, `make_thunk`, and related initializer routines.

## State Mutations

Important mutable state updated in this chunk:

- Class flags: `CLASSTYPE_EMPTY_P`, `CLASSTYPE_NEARLY_EMPTY_P`, `CLASSTYPE_CONTAINS_EMPTY_CLASS_P`, `CLASSTYPE_LITERAL_P`, `CLASSTYPE_NON_AGGREGATE`, `CLASSTYPE_NON_LAYOUT_POD_P`, `CLASSTYPE_NON_STD_LAYOUT`, `CLASSTYPE_NON_POD_AGGREGATE`, `CLASSTYPE_NON_AGGREGATE_POD`, `CLASSTYPE_HAS_MUTABLE`, lazy special-member flags, vtable state, and key method state.
- Type flags: `TYPE_NEEDS_CONSTRUCTING`, `TYPE_HAS_NONTRIVIAL_DESTRUCTOR`, `TYPE_HAS_COMPLEX_*`, `TYPE_HAS_COPY_*`, `TYPE_HAS_DEFAULT_CONSTRUCTOR`, `TYPE_HAS_CONSTEXPR_CTOR`, `TYPE_POLYMORPHIC_P`, `TYPE_VFIELD`, `TYPE_FIELDS`, `TYPE_BINFO`, `TYPE_SIZE`, `TYPE_ALIGN`, and variants.
- Declaration flags: `DECL_VINDEX`, `DECL_VIRTUAL_P`, `DECL_PURE_VIRTUAL_P`, `DECL_FIELD_IS_BASE`, `DECL_FIELD_ABI_IGNORED`, `DECL_FIELD_CXX_ZERO_WIDTH_BIT_FIELD`, `DECL_IN_AGGR_P`, `TREE_PRIVATE`, `TREE_PROTECTED`, `DECL_ACCESS`, `DECL_ABSTRACT_ORIGIN`, and clone chains.
- Binfo state: `BINFO_OFFSET`, `BINFO_PRIMARY_P`, `BINFO_LOST_PRIMARY_P`, `BINFO_INHERITANCE_CHAIN`, `BINFO_VTABLE`, `BINFO_VIRTUALS`, `BINFO_NEW_VTABLE_MARKED`, and vcall index state on virtual-list nodes.
- Temporary marker state: `IDENTIFIER_MARKED` is set and cleared during ABI tag walks.
- Translation-unit state: `keyed_classes`, `sizeof_biggest_empty_class`, and `enum_to_min_precision` can be updated.

## Risks And Edge Cases

- `build_base_path` has many context-sensitive branches. Incorrect fixed-type detection, NSDMI handling, constructor/destructor in-charge handling, or null wrapping can produce wrong virtual-base addresses or duplicated side effects.
- Virtual-base conversions during base initialization rely on `current_vtt_parm` because the object vptr may not yet describe the final layout.
- `add_method` interleaves overload resolution rules, inherited constructors, constraints, and explicit-object member rules. Small changes can affect ambiguous lookup, P0848 special-member eligibility, or inherited constructor merging.
- ABI tag logic uses `IDENTIFIER_MARKED` as mutable global marker state. Missing cleanup can suppress later diagnostics or add duplicate inherited tags.
- Empty-subobject layout conflict detection must match ABI rules for empty bases, `[[no_unique_address]]`, arrays, virtual bases, and cv-similar empty classes across ABI versions.
- `CLASSTYPE_AS_BASE` generation is sensitive to non-layout-POD and empty-class state. Replacing it with the complete type when sizes match must preserve user alignment.
- Wide bit-field handling temporarily changes field names, field sizes, alignment, and modes. Missing restoration can affect both layout and later expression typing.
- Flexible array checks intentionally avoid repeating diagnostics for nested types already checked, but must still catch cases where a derived/member object follows a base or nested type's trailing flexible member.
- Constructor/destructor cloning mutates `DECL_CHAIN` and overload sets. Ordering matters because destructor clone order corresponds to virtual table layout.
- The chunk boundary is inside `finish_struct_1`; final side effects after static-member mode completion are not visible here, so whole-function completion cannot be inferred from this chunk alone.

## Unresolved Cross-Chunk References

- `finish_struct_1` continues after line 8144. Later chunks must cover visibility constraints, vtable finishing, VTT building, variable completion, warnings, dumps, and any final class-pop or debug hooks.
- Vtable initializer generation is only declared or called here. Implementations of `build_vtbl_initializer`, `accumulate_vtbl_inits`, `build_rtti_vtbl_entries`, `build_vcall_and_vbase_vtbl_entries`, `initialize_vtable`, `finish_vtbls`, and related functions occur after this chunk.
- Construction vtables and VTT support are only partly referenced here. `build_ctor_vtbl_group`, `build_vtt`, `build_vtt_inits`, `dfs_build_secondary_vptr_vtt_inits`, and `dfs_fixup_binfo_vtbls` remain outside the visible range.
- Fixed-type/devirtualization support is referenced by `build_base_path` and `build_vtbl_ref`, but `fixed_type_or_null` is implemented after this chunk.
- Class stack operations are represented by globals and early helpers only; push/pop/open-class management appears later in the file.
- Dumping helpers for class hierarchy, vtables, VTTs, and thunks are prototyped here but implemented outside this chunk.
- `propagate_class_warmth_attribute` is called in `check_bases_and_members` but its implementation is outside the chunk.


### chunk_913fe4795103_0002 lines 8145-11115

# Chunk Research: chunk_913fe4795103_0002

Source path: `sources/gcc/gcc/cp/class.cc`  
Line range: 8145-11115

## Scope And Role

This chunk is the closing part of GCC C++ class completion plus a large set of class-scope, overload-address resolution, class emptiness, hierarchy dumping, vtable, VTT, construction-vtable, and inheritance-query helpers. The range starts inside `finish_struct_1`, after layout and member analysis have already happened, and ends at the generated GC include `#include "gt-cp-class.h"`.

The central responsibilities visible here are:

- Finalizing a completed class type: vtables, VTTs, diagnostics, debug output, OpenMP variant finalization, and local-type keying.
- Managing `current_class_*` and language-linkage stacks during nested class parsing.
- Resolving overloaded function names against pointer/reference function target types.
- Recording class-scope name uses so later declarations that change lookup meaning can be diagnosed.
- Dumping class hierarchy, vtables, VTTs, and thunk trees for GCC diagnostics/debug dumps.
- Building complete and construction vtables, VTT initializers, vbase offsets, vcall offsets, RTTI entries, and ordinary virtual-function slots.
- Providing small public inheritance and enclosing-class predicates.

## APIs And Entry Points

Externally visible or file-scope functions in this chunk:

- `unreverse_member_declarations(tree t)`: restores `CLASSTYPE_DECL_LIST` and the non-`TYPE_DECL` prefix of `TYPE_FIELDS` to source declaration order.
- `propagate_class_warmth_attribute(tree t)`: propagates class-level `hot` or `cold` attributes to function members via `maybe_propagate_warmth_attributes`.
- `finish_struct(tree t, tree attributes)`: completes class definition processing, including template-specific completion, `std::initializer_list` validation, class-scope pop, OpenMP declare-variant finalization, and local type keying.
- `resolves_to_fixed_type_p(tree instance, int *nonnull)`: reports whether an expression has a known dynamic type equal to its static type, returning `-1` for constructor/destructor contexts.
- Class and language scope APIs: `init_class_processing`, `pushclass`, `popclass`, `push_class_stack`, `pop_class_stack`, `currently_open_class`, `currently_open_derived_class`, `outermost_open_class`, `current_nonlambda_class_type`, `push_nested_class`, `pop_nested_class`, `current_lang_depth`, `push_lang_context`, and `pop_lang_context`.
- Type-instantiation APIs: `instantiate_type` plus static `resolve_address_of_overloaded_function`.
- Class utility APIs: `build_self_reference`, `is_empty_class`, `is_really_empty_class`, `maybe_note_name_used_in_class`, `note_name_declared_in_class`, `get_vtbl_decl_for_binfo`, `vptr_via_virtual_p`, `debug_class`, and `debug_thunks`.
- Vtable/VTT implementation helpers: `finish_vtbls`, `initialize_vtable`, `build_vtt`, `binfo_ctor_vtable`, `build_vtt_inits`, `dfs_build_secondary_vptr_vtt_inits`, `dfs_fixup_binfo_vtbls`, `build_ctor_vtbl_group`, `accumulate_vtbl_inits`, `dfs_accumulate_vtbl_inits`, `build_vtbl_initializer`, `build_vcall_and_vbase_vtbl_entries`, `build_vbase_offset_vtbl_entries`, `build_vcall_offset_vtbl_entries`, `add_vcall_offset_vtbl_entries_r`, `add_vcall_offset_vtbl_entries_1`, `add_vcall_offset`, and `build_rtti_vtbl_entries`.
- Inheritance/context predicates: `uniquely_derived_from_p`, `publicly_uniquely_derived_p`, `publicly_virtually_derived_p`, and `common_enclosing_class`.

Important static state introduced or used in this range:

- `fixed_type_or_null_ref_ht`: recursion guard for reference variable initializer inspection.
- `abort_fndecl_addr`: cached converted address of `__cxa_pure_virtual`/`abort_fndecl` for pure virtual vtable slots.
- `dvirt_fn`: cached declaration for `__cxa_deleted_virtual`.
- `secondary_vptr_vtt_init_data`: local traversal payload for secondary VTT entries.

## Control Flow

The visible tail of `finish_struct_1` performs post-layout finalization: constrains visibility, calls `finish_vtbls`, builds the VTT, warns for non-virtual destructors in polymorphic non-final classes, completes queued variables, warns about hidden overloaded virtuals, lets the target adjust the class definition, suppresses debug info if requested, saves vtable verification data, dumps hierarchy data, emits type debug info, and validates `transparent` aggregate constraints.

`finish_struct` is the public completion wrapper. It reverses member lists, applies attributes, temporarily moves diagnostics to the class declaration location, then splits into template and non-template paths. The template path marks aggregate-disqualifying members, injects a dependent artificial `operator=` `USING_DECL`, fabricates zero size to make the type complete, builds a limited pure-virtual list for parameter checks, remembers packing alignment, updates aggregate flags according to dialect, and fixes variants. The non-template path calls `finish_struct_1`. After either path it warns about overly private classes, validates the internal shape of `std::initializer_list`, restores location, clears `TYPE_BEING_DEFINED`, pops class scope, finalizes OpenMP member variant attributes, optionally emits a local `TAG_DEFN`, and keys local non-lambda types.

`fixed_type_or_null` recursively peels expression wrappers to infer exact dynamic class type and non-nullness. It handles constructor calls and save expressions, pointer arithmetic with constant offsets, conversions, address expressions, component references, direct class objects, arrays of class objects, `this` in constructors/destructors or NSDMI contexts, and reference variables initialized by non-dependent expressions. It deliberately returns unknown for indirect references to indirect types, non-location `VIEW_CONVERT_EXPR`, nonconstant pointer arithmetic, and most reference cases without usable initializers.

Class-scope stack flow is explicit: `pushclass` saves current class name/type/access and per-class lookup-use state, grows `current_class_stack` when needed, sets default access from class-vs-struct syntax, invalidates stale lookup cache when entering an unrelated top-level class, and either pushes a fresh class binding level or restores `previous_class_level`. `popclass` pops the binding level, restores saved globals, and deletes any per-class `names_used` splay tree. Hidden-stack markers cause lookup helpers such as `currently_open_class`, `currently_open_derived_class`, and `outermost_open_class` to stop at concealed enclosing scopes.

`resolve_address_of_overloaded_function` implements `[over.over]` selection for conversions from an overload set to a function pointer, function reference, or pointer-to-member-function target. It first validates the target type and computes the target function type. If a non-template overload can match, it prefers those and avoids template instantiation. Otherwise it deduces template arguments, instantiates return types and `noexcept` when needed, filters by constraints, and chooses the most specialized or most constrained candidate. It diagnoses no match or ambiguity, handles member-function address syntax including explicit-object member functions and MS extensions, redirects multiversioned functions to dispatchers, marks the selected function used unless only probing conversions, performs deferred access checks through the `BASELINK` access path, and returns either an address expression or a function lvalue for reference targets.

Vtable construction starts in `finish_vtbls`, which accumulates primary and secondary non-virtual vtables in inheritance-graph order, then virtual-base vtables, and initializes the complete vtable declaration. `build_vtt` calls `build_vtt_inits`; when virtual bases require a VTT, it creates a VTT array object, initializes it, links it into `CLASSTYPE_VTABLES`, and dumps it.

`build_vtt_inits` recursively builds complete and secondary VTTs. For non-top-level subobjects it first builds a construction-vtable group and records `BINFO_SUBVTT_INDEX`. It emits the primary vtable pointer, recurses into non-virtual bases, DFS-walks eligible subobjects to emit secondary vptr entries and record `BINFO_VPTR_INDEX`, then either recurses over virtual bases for the top-level VTT or restores scribbled `BINFO_VTABLE` state for secondary VTTs.

`build_ctor_vtbl_group` creates hidden construction vtables for a base subobject in a most-derived type, accumulates initializers for the subobject and its virtual bases, retargets the temporary declaration to the final array type, initializes it, links it to `CLASSTYPE_VTABLES`, and dumps it. `accumulate_vtbl_inits` filters out irrelevant construction-vtable subobjects, delegates actual vtable emission to `dfs_accumulate_vtbl_inits`, then recurses over non-virtual bases in parallel with the original binfo layout.

`build_vtbl_initializer` constructs each vtable fragment. It initializes `vtbl_init_data`, emits RTTI and offset-to-top entries, allocates a signature-tracking vector for vcall offsets, emits vcall/vbase offsets, clears temporary path marks on virtual bases, inserts target-specific padding between data entries, appends data entries in ABI order, and then appends ordinary virtual-function entries. Function slots may be zeroed for lost primaries or virtual destructors in constructor/abstract vtables, redirected to `__cxa_pure_virtual` or `__cxa_deleted_virtual`, or replaced by generated thunks for `this`/vcall adjustment. Descriptor targets emit `FDESC_EXPR` entries instead of plain function addresses.

## State And Data

Class completion mutates many `tree` flags and per-type fields:

- Member list order: `CLASSTYPE_DECL_LIST`, `TYPE_FIELDS`, and `DECL_CHAIN`.
- Type attributes and variants: `TYPE_ATTRIBUTES`, `TYPE_SIZE`, `TYPE_SIZE_UNIT`, `TYPE_PRECISION`, `TYPE_BEING_DEFINED`, `CLASSTYPE_NON_AGGREGATE`, `CLASSTYPE_PURE_VIRTUALS`, and type variants.
- Vtable/VTT state: `BINFO_VTABLE`, `BINFO_VPTR_INDEX`, `BINFO_SUBVTT_INDEX`, `BINFO_VPTR_FIELD`, `BINFO_VTABLE_PATH_MARKED`, `CLASSTYPE_VTABLES`, `CLASSTYPE_VCALL_INDICES`, and `BINFO_NEW_VTABLE_MARKED`.
- Scope globals: `current_class_depth`, `current_class_stack`, `current_class_name`, `current_class_type`, `current_access_specifier`, `class_binding_level`, `previous_class_level`, `current_lang_base`, and `current_lang_name`.
- Diagnostics/debug state: `input_location`, `class_dump_id`, dump flags, `global_dc->m_pedantic_errors`, and warning flags such as `warn_nonvdtor` and `warn_overloaded_virtual`.

`maybe_note_name_used_in_class` stores class-scope lookup uses in a per-stack-entry splay tree keyed by identifier. Values are location-wrapper `VIEW_CONVERT_EXPR` nodes containing the declaration meaning at the use site. `note_name_declared_in_class` later compares a new declaration against that saved meaning and emits `-Wchanges-meaning` diagnostics when the completed class scope would change lookup.

Vtable data is accumulated in `vec<constructor_elt, va_gc>` vectors. `build_vtbl_initializer` builds non-function entries in reverse then appends them in ABI order before ordinary virtual entries. Vcall offset tracking uses `vid->fns` to avoid duplicate entries for identical signatures and virtual destructor pairs.

`common_enclosing_class` temporarily marks `TYPE_MARKED_P` on the first context chain, scans the second chain for the first marked type, then clears marks on the first chain before returning.

## Dependencies

This chunk depends heavily on GCC C++ front-end tree conventions and helpers from earlier/later `class.cc` and other `cp/` files:

- Tree and class macros such as `TYPE_BINFO`, `BINFO_BASE_ITERATE`, `BINFO_TYPE`, `BINFO_OFFSET`, `BINFO_VIRTUAL_P`, `BINFO_PRIMARY_P`, `BINFO_LOST_PRIMARY_P`, `CLASSTYPE_*`, `DECL_*`, `TREE_CODE`, `TREE_TYPE`, and `TREE_CHAIN`.
- Class-layout and completion helpers defined before this range, including `finish_struct_1`, `layout_vtable_decl`, `build_vtable`, `find_final_overrider`, `same_signature_p`, `accessible_nvdtor_p`, `warn_hidden`, `maybe_warn_about_overly_private_class`, `fixup_type_variants`, and `fixup_attribute_variants`.
- Template and overload machinery such as `lkp_iterator`, `fn_type_unification`, `most_specialized_instantiation`, `most_constrained_function`, `constraints_satisfied_p`, `maybe_instantiate_decl`, `instantiate_decl`, `maybe_instantiate_noexcept`, `mark_used`, `perform_or_defer_access_check`, and `print_candidates`.
- ABI and vtable helpers such as `mangle_vtt_for_type`, `mangle_ctor_vtbl_for_type`, `make_thunk`, `finish_thunk`, `get_tinfo_decl`, `build_address`, `initialize_artificial_var`, `dfs_walk_once`, `dfs_walk_all`, `copied_binfo`, `binfo_via_virtual`, and `binfo_for_vbase`.
- Target and global configuration hooks: `targetm.cxx.adjust_class_at_definition`, `TARGET_VTABLE_DATA_ENTRY_DISTANCE`, `TARGET_VTABLE_USES_DESCRIPTORS`, `TARGET_HAS_FMV_TARGET_ATTRIBUTE`, `flag_rtti`, `flag_vtable_verify`, `flag_openmp`, `flag_concepts`, `flag_noexcept_type`, `flag_ms_extensions`, and dialect flags.
- Debug/dump infrastructure: `dump_begin`, `dump_end`, `type_as_string`, `expr_as_string`, `decl_as_string`, and `TDF_SLIM`.
- Runtime ABI declarations: `abort_fndecl` for pure virtual calls and lazily created or looked-up `__cxa_deleted_virtual`.

The final include `gt-cp-class.h` is generated by GCC's gengtype machinery and supplies GC metadata for GTY roots declared in this file.

## Risks And Edge Cases

- The range begins inside `finish_struct_1`; earlier invariants from layout, base checking, implicit-member generation, and virtual override setup are required before the visible finalization calls are valid.
- `finish_struct` has a special template path that deliberately makes the type appear complete with zero size. Treating it like the non-template path would incorrectly assume full layout and vtable state are available.
- The artificial dependent `operator=` `USING_DECL` inserted for class templates is not part of the template decl list and is expected to disappear at instantiation. Moving list logic around it can break lookup recursion avoidance.
- `fixed_type_or_null_ref_ht` is intended to be empty outside a recursive reference-initializer walk. Missing removal on an early exit would poison later fixed-type queries.
- `resolves_to_fixed_type_p` returns `-1` in constructor/destructor contexts, not just boolean truth. Callers must preserve the distinction because virtual bases may not be laid out as in the most-derived object.
- `pushclass`/`popclass` maintain parallel global stacks and binding levels. Any mismatch leaks current class state, access defaults, hidden markers, or the `names_used` splay trees.
- `current_lang_base->pop()` assumes a matching `push_lang_context`; no local guard checks underflow in this chunk.
- Overload address resolution has many diagnostic modes controlled by `tsubst_flags_t`. Accidentally marking a function used, instantiating a template, or issuing an error during a conversion-probing path can break SFINAE or overload resolution.
- Member-function address handling distinguishes implicit-object and explicit-object members, pointer-to-member syntax, and MS extensions. The comments cite known diagnostic mismatch risks around PR113075.
- Vtable and VTT construction mutates `BINFO_VTABLE` temporarily using `TREE_LIST` wrappers. `dfs_fixup_binfo_vtbls` must run after secondary VTT construction or later code can see construction-vtable pointers instead of final vtables.
- Vbase/vcall offsets rely on negative indices, target-specific entry spacing, inheritance-graph ordering, primary-base chains, and lost-primary handling. Small ordering changes can break ABI layout.
- `BINFO_VTABLE_PATH_MARKED` is cleared only for `CLASSTYPE_VBASECLASSES(t)` after vbase offset emission. Missing a mark or clearing the wrong binfo can duplicate or omit vbase offset entries.
- Vtable slots for pure, deleted, lost-primary, constructor-vtable destructor, and abstract-class destructor cases intentionally use sentinel functions or zero. These are both ABI and optimization-sensitive, especially for speculative devirtualization.
- `common_enclosing_class` uses `TYPE_MARKED_P` as temporary state. It must clear all marks on `ctx1`'s chain before returning; the current code does so after scanning, but future early returns inside the marked region would be risky.

## Unresolved Cross-Chunk References

- The definition and earlier body of `finish_struct_1` are before line 8145; this chunk only shows its finalization tail.
- Many helpers called during completion and vtable construction are declared near the top of `class.cc` or defined in earlier chunks, including layout, override, thunk, method, and base lookup routines.
- `vtbl_init_data` is defined near the beginning of the file, outside this chunk; this range only shows its use.
- The producer and consumers of `CLASSTYPE_VCALL_INDICES`, `BINFO_NEW_VTABLE_MARKED`, `BINFO_VIRTUALS`, `BV_*` entries, and construction-vtable `TREE_LIST` encodings are only partially visible here.
- Front-end overload, template, constraint, module, OpenMP, target multiversioning, debug, and RTTI helpers live outside this file range.
- `gt-cp-class.h` is included at the end but generated elsewhere; GC marking behavior for `abort_fndecl_addr`, `dvirt_fn`, and other GTY roots is not visible in this source chunk.

