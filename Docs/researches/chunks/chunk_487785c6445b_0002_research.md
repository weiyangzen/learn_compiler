# Chunk Research: chunk_487785c6445b_0002

Source: `sources/gcc/gcc/fortran/decl.cc`
Line range: 9608-13081

## Scope

This chunk covers the latter declaration-matching layer in the Fortran front end. It begins just after the per-entity attribute matcher and contains statement matchers for standalone attributes, Cray pointers, access control, parameters, SAVE/STATIC/AUTOMATIC, module procedures, derived type and DEC structure openings, enum/enumerator declarations, type-bound procedures and generics, finalizers, and several `!GCC$` directive matchers.

The functions mostly return `match` (`MATCH_YES`, `MATCH_NO`, `MATCH_ERROR`) and mutate parser-wide state such as `gfc_current_locus`, `current_attr`, `current_ts`, `current_as`, `gfc_new_block`, namespace symbol tables, current interface lists, and directive flags.

## APIs and Entry Points

- `attr_decl()` parses optional `::` and comma-separated entity names by repeatedly calling `attr_decl1()` from the prior chunk.
- Attribute statement matchers initialize `current_attr` and delegate to `attr_decl()`: `gfc_match_external`, `gfc_match_intrinsic`, `gfc_match_allocatable`, `gfc_match_codimension`, `gfc_match_contiguous`, `gfc_match_dimension`, `gfc_match_target`, plus block-restricted `gfc_match_intent`, `gfc_match_optional`, and Cray-special `gfc_match_pointer`.
- `cray_pointer_decl()` parses `POINTER (ptr, pointee)` pairs, marks pointer/pointee attributes, validates integer pointer type and pointee array specs, and links `cpte->cp_pointer = cptr`.
- `access_attr_decl(st)`, `gfc_match_private(st)`, and `gfc_match_public(st)` parse access statements for module symbols, generic specs, DTIO, intrinsic operators, and user operators.
- `gfc_match_protected()` parses module-only `PROTECTED` entity lists.
- `do_parm()` and `gfc_match_parameter()` parse `PARAMETER` statements, including legacy no-parentheses form.
- `gfc_match_automatic()` and `gfc_match_static()` implement DEC `AUTOMATIC`/`STATIC` entity lists gated by `flag_dec_static`.
- `gfc_match_save()` parses blanket and entity-list `SAVE`, including `/common/` names and BLOCK restrictions.
- `gfc_match_value()`, `gfc_match_volatile()`, and `gfc_match_asynchronous()` parse F2003 attribute statements, with VOLATILE/ASYNCHRONOUS host-associated symbol handling.
- `gfc_match_submod_proc()` parses abbreviated `MODULE PROCEDURE` declarations in module/submodule `CONTAINS`.
- `gfc_match_modproc()` parses `MODULE PROCEDURE` lists in generic module interfaces and inserts module procedures into the active interface.
- `check_extended_derived_type()` validates a parent type named in `EXTENDS`.
- `gfc_get_type_attr_spec()` parses derived type attributes: `PRIVATE`, `PUBLIC`, `BIND(C)`, `ABSTRACT`, and `EXTENDS(name)`.
- `get_struct_decl()`, `gfc_match_map()`, `gfc_match_union()`, and `gfc_match_structure_decl()` create DEC structure/union/map type symbols.
- `gfc_match_type(st)` disambiguates DEC `TYPE` as a `PRINT` alias versus derived type declarations and `TYPE IS`.
- `gfc_match_derived_decl()` opens a derived type definition, including generic/type symbol setup, PDT argument lists, inheritance component insertion, access propagation, `BIND(C)`, `ABSTRACT`, and `gfc_new_block`.
- `gfc_mod_pointee_as()` adjusts Cray pointee array specs.
- `gfc_match_enum()`, `enum_initializer()`, `enumerator_decl()`, and `gfc_match_enumerator_def()` parse F2003 enum/enumerator declarations.
- `match_binding_attributes()` parses type-bound binding attributes and procedure pointer component attributes.
- `match_procedure_in_type()` parses specific `PROCEDURE` bindings in derived type `CONTAINS`.
- `match_generic_stmt()`, `match_typebound_generic()`, and `gfc_match_generic()` parse standalone F2018 `GENERIC` statements or type-bound generic bindings.
- `gfc_match_final_decl()` parses `FINAL` procedure declarations in derived type `CONTAINS`.
- `ext_attr_list` defines accepted `!GCC$ ATTRIBUTES` names.
- `gfc_match_gcc_attributes()`, `gfc_match_gcc_unroll()`, `gfc_match_gcc_builtin()`, `gfc_match_gcc_ivdep()`, `gfc_match_gcc_vector()`, and `gfc_match_gcc_novector()` parse GCC-specific directives and update symbol/directive state.

## Control Flow

Many statement matchers follow a common pattern: verify context and standard/flag gating, consume optional `::`, iterate comma-separated names, mutate attributes or namespace entries, and require end-of-statement. Syntax errors generally call `gfc_error()` or `gfc_syntax_error()` and return `MATCH_ERROR`; ambiguous grammar points return `MATCH_NO` so another matcher can try.

The access-control path starts with `gfc_match_private()` or `gfc_match_public()`. A blank statement sets `ST_PRIVATE` or `ST_PUBLIC` only in valid module contexts. A listed statement sets `ST_ATTR_DECL` and calls `access_attr_decl()`, which dispatches on `gfc_match_generic_spec()` results and updates symbol access, derived-type access inside generics, namespace operator access arrays, or user-operator access.

The derived-type opening path starts with `gfc_match_type()` for DEC `TYPE` ambiguity or directly with `gfc_match_derived_decl()`. Attribute specs are consumed first, `EXTENDS` is resolved by `check_extended_derived_type()`, optional `::` is enforced after attributes, the type name is matched, and a generic symbol plus upper-case internal derived-type symbol are created or reused. Parameterized types call `gfc_match_formal_arglist()`. Extension types synthesize the parent component and copy parent type parameters before `gfc_new_block` is set.

Type-bound procedure parsing is split between specific and generic bindings. `match_procedure_in_type()` creates a `gfc_typebound_proc` from optional interface and binding attributes, inserts it into the derived type namespace `tb_sym_root`, creates/references the target procedure symbol, and supports comma-separated binding lists. `match_typebound_generic()` creates or extends generic binding nodes in `tb_sym_root`, `tb_uop_root`, or `tb_op[]`; its targets are stored as `gfc_tbp_generic` entries for later resolution. `gfc_match_generic()` selects standalone versus type-bound parsing based on standard options and current state.

Enum parsing starts with `gfc_match_enum()` for the block opener. `gfc_match_enumerator_def()` sets `current_ts` to `INTEGER(C_INT)`, sets `current_attr` to `FL_PARAMETER`, and loops over `enumerator_decl()`. Each enumerator builds a symbol, optionally parses an initializer only when `::` was seen, otherwise increments `last_initializer`, attaches the init expression, and records enum history.

GCC directives are terminal matchers. They do not return `MATCH_NO` for syntax ambiguity once invoked by the directive scanner. Attribute directives build a temporary attribute mask then apply it to named symbols; loop/vector directives toggle globals consumed later by parsing or code generation.

## State and Mutation

- `current_attr` and `current_ts` are repeatedly cleared and configured as shared parser state before delegating to lower-level declaration builders.
- `current_as` is freed and nulled at the end of enumerator parsing; Cray pointee parsing uses local `as` then attaches it to the pointee symbol.
- `gfc_current_locus` is used for diagnostics, declaration locations, and some rollback points, especially in `gfc_match_type()`, `gfc_match_modproc()`, and DEC structure matchers.
- `gfc_new_block` is set by `gfc_match_submod_proc()`, `gfc_match_map()`, `gfc_match_union()`, `gfc_match_structure_decl()`, and `gfc_match_derived_decl()` to hand the parser the just-opened block symbol.
- Namespace state is mutated through `gfc_current_ns`, including `save_all`, `seen_save`, `operator_access[]`, `op[]`, `uop_root`, `sym_root`, and type-bound roots in `f2k_derived`.
- Symbols receive attributes through helpers such as `gfc_add_access`, `gfc_add_flavor`, `gfc_add_save`, `gfc_add_value`, `gfc_add_volatile`, `gfc_add_asynchronous`, `gfc_add_procedure`, `gfc_add_generic`, `gfc_add_function`, and `gfc_add_ext_attribute`.
- `last_initializer` and enum history are updated while parsing enumerators and cleaned on enum definition errors.
- `directive_unroll`, `directive_ivdep`, `directive_vector`, `directive_novector`, and `gfc_vectorized_builtins` are set by GCC directive matchers.
- Static counters in DEC structure/map/union matchers generate invalid-Fortran internal names (`SS$`, `MM$`, `UU$`) for anonymous or compiler-created types.

## Dependencies

This chunk depends heavily on parser primitives (`gfc_match`, `gfc_match_name`, `gfc_match_symbol`, `gfc_match_char`, `gfc_match_eos`, `gfc_gobble_whitespace`, `gfc_peek_ascii_char`), diagnostics (`gfc_error`, `gfc_error_now`, `gfc_syntax_error`, `gfc_notify_std`), namespace/symbol APIs (`gfc_get_symbol`, `gfc_find_symbol`, `gfc_find_symtree`, `gfc_get_sym_tree`, `gfc_new_symtree`, `gfc_get_namespace`), and declaration builders/checkers (`build_sym`, `add_init_expr_to_sym`, `gfc_check_assign_symbol`, `gfc_set_default_type`, `gfc_match_formal_arglist`).

Semantic helpers outside this chunk provide many constraints: `attr_decl1()`, `match_intent_spec()`, `check_function_name()`, `find_special()`, `gfc_find_dt_in_generic()`, `gfc_default_initializer()`, `gfc_hash_value()`, `gfc_dt_upper_string()`, `gfc_comp_struct()`, `gfc_is_intrinsic_typename()`, `gfc_match_print()`, `gfc_match_type_is()`, `gfc_add_explicit_interface()`, and enum-history helpers.

The chunk also depends on global option/target state: `flag_cray_pointer`, `flag_dec_static`, `flag_dec_structure`, `flag_dec`, `gfc_option.allow_std`, `gfc_current_form`, `global_options`, `fast_math_flags_set_p()`, and `targetm.get_multilib_abi_name()`.

## Risks and Edge Cases

- Several functions mutate symbols before all syntax is known. `gfc_match_modproc()` explicitly saves/restores the interface list on syntax failure, but other matchers rely on broader parser rejection/cleanup behavior.
- `gfc_match_private()` checks `prev->previous` in the `COMP_DERIVED_CONTAINS` case without guarding `prev` itself in that expression; this appears to rely on state-stack invariants.
- `cray_pointer_decl()` can leak or leave partial symbol attributes if an error occurs after adding pointer/pointee attributes. The local array spec is freed only on some paths.
- `gfc_match_derived_decl()` has complex reuse of an existing generic symbol and hidden upper-case derived-type symbol. Incorrect ordering could produce duplicate definitions, wrong access propagation, or stale `declared_at` diagnostics.
- PDT extension handling shallow-copies formal argument symbols from the parent list; correctness depends on later namespace ownership and resolution rules outside this chunk.
- `enum_initializer()` returns `NULL` after allocating `result` when range checking fails; unless the diagnostic path owns the partially created expression elsewhere, this is a potential small leak.
- `match_generic_stmt()` inserts new interface nodes at `*generic_tail`, but `generic_tail` points to the head pointer, so new specifics are prepended. Duplicate checking iterates from the current head before insertion and depends on symbol names being stable.
- `match_typebound_generic()` creates placeholder target symtrees for specific bindings that may not yet exist; later resolution must validate that they refer to specific type-bound procedures.
- GCC builtin directive parsing stores allocated builtin-name strings in `gfc_vectorized_builtins` unless an existing entry is found. Lifetime is intentionally process/global, but this is global mutable state keyed by strings formed here.

## Unresolved Cross-Chunk References

- `attr_decl1()` immediately precedes this chunk and defines the per-entity workhorse used by `attr_decl()` and most simple attribute matchers.
- Earlier declaration parsing helpers define and consume `current_attr`, `current_ts`, `current_as`, `colon_seen`, `build_sym()`, `add_init_expr_to_sym()`, and `set_binding_label()`.
- Procedure declaration logic before this chunk declares `match_binding_attributes()` and calls `match_procedure_in_type()` through `gfc_match_procedure()`, so edits to binding-attribute behavior affect both procedure declarations and this chunk's type-bound paths.
- Parser state transitions for `gfc_new_block` are handled outside this chunk by the higher-level parse routines for derived types, structures, maps, unions, module procedures, enum blocks, and contains sections.
- Later semantic passes must validate derived-type components, `BIND(C)` interoperability, type-bound procedure resolution, finalizer signatures, generic ambiguity, enum kind lowering for `-fshort-enums`, and GCC directive effects.
