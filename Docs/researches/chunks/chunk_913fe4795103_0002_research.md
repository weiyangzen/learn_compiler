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
