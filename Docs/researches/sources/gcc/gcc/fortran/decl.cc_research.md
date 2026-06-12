# Research: sources/gcc/gcc/fortran/decl.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_db46d2b9c50e_0001: lines 1-9607
- chunk_487785c6445b_0002: lines 9608-13081

## Synthesized Findings

### chunk_db46d2b9c50e_0001 lines 1-9607

# Chunk Research: chunk_db46d2b9c50e_0001

Source: `sources/gcc/gcc/fortran/decl.cc`
Line range: 1-9607

## Scope

This chunk contains the first 9607 lines of GCC Fortran's declaration matcher. It covers DATA statement parsing, type and attribute declaration matching, parameterized derived type instantiation, `IMPLICIT` and `IMPORT` handling, `BIND(C)` parsing and interoperability checks, procedure/function/subroutine/ENTRY matching, END statement matching, and the start of attribute declaration handling. The chunk ends immediately after `attr_decl1` and before the generic attribute-declaration matcher body.

## APIs and Entry Points

- `gfc_in_match_data`, `gfc_match_data`, `gfc_free_data`, `gfc_reject_data`: public DATA-statement helpers and parser entry point.
- `gfc_match_decl_type_spec`, `gfc_match_kind_spec`, `gfc_match_char_spec`, `gfc_match_null`: reusable matchers for declaration type specs, kind specs, character selectors, and `NULL()` initializers.
- `gfc_get_pdt_instance`, `gfc_insert_parameter_exprs`, `gfc_correct_parm_expr`: parameterized derived type (PDT) substitution and instance generation.
- `gfc_match_implicit_none`, `gfc_match_implicit`, `gfc_match_import`: specification-part statement matchers that mutate namespace implicit/import policy.
- `gfc_match_bind_c_stmt`, `gfc_match_bind_c`, `gfc_verify_c_interop`, `gfc_verify_c_interop_param`, `verify_com_block_vars_c_interop`, `verify_bind_c_sym`: `BIND(C)` parsing plus C interoperability validation.
- `gfc_match_data_decl`: main data declaration statement matcher. It ties together current type spec, attributes, per-variable declarations, initializers, and component rollback.
- `gfc_match_prefix`, `gfc_match_formal_arglist`, `gfc_match_function_decl`, `gfc_match_subroutine`, `gfc_match_entry`, `gfc_match_procedure`: procedure declaration matchers.
- `gfc_match_end`: central END statement matcher for program units, derived types, blocks, constructs, enums, and OpenMP metadirectives.
- `gfc_set_constant_character_len`, `gfc_free_enum_history`: public utility helpers used by declaration resolution and enum handling.
- `attr_decl1`: first helper for attribute declaration statements; the higher-level attribute declaration API continues after this chunk.

## Local Static State

- Declaration statement state: `current_ts`, `current_attr`, `current_as`, `colon_seen`, `attr_seen`, `old_char_selector`.
- `BIND(C)` state: `curr_binding_label`, `num_idents_on_line`, `has_name_equals`.
- DATA state: `in_match_data` and namespace-owned `gfc_data` chains.
- Enum state: `last_initializer`, `enum_history`, `max_enum`.
- Procedure/parser state exposed here: `gfc_new_block`, `gfc_matching_function`, `directive_unroll`, `directive_ivdep`, `directive_vector`, `directive_novector`, `gfc_vectorized_builtins`.
- PDT temporary state: `saved_kind_expr`, `decl_type_param_list`, `type_param_spec_list`.
- Character-length cleanup helpers `discard_pending_charlen` and `discard_pending_charlens` remove unattached `gfc_charlen` nodes from `gfc_current_ns->cl_list` on rejected declarations.

Most parser functions communicate through global parser state (`gfc_current_locus`, `gfc_current_ns`, `gfc_state_stack`, `current_interface`, `new_st`) and through symbol-table mutations rather than through pure return values.

## Control Flow

### DATA and Old-Style Initialization

`gfc_match_data` checks statement context, sets `in_match_data`, then repeatedly parses `/var-list/value-list/` groups. `top_var_list` and `var_element` parse variables and implied-do lists; `top_val_list` and `match_data_constant` parse constants, repeat counts, `NULL()`, structure constructors, parameters, and initial-data-target cases. Parsed data is prepended to `gfc_current_ns->data`; failures call `gfc_free_data` or `gfc_free_data_all`.

`match_old_style_init` translates `INTEGER I /2/`-style initialization into a DATA-like node attached to the namespace. `match_clist_expr` handles old-style component initializer lists by building scalar or array constructor expressions and checking array sizes.

### Type Specs, Character Lengths, and Variables

`gfc_match_decl_type_spec` recognizes intrinsic specs, `BYTE`, `TYPE(...)`, `CLASS(...)`, DEC `RECORD`, nested `STRUCTURE`, PDT type parameter lists, and derived-type constructor/generic symbol interactions. It can defer association while `gfc_matching_function` is true.

`gfc_match_kind_spec`, `match_char_kind`, `char_len_param_value`, `match_char_length`, and `gfc_match_char_spec` parse kind and length selectors. They simplify constant expressions where possible, preserve PDT parameter expressions in `saved_kind_expr`, and use `gfc_undo_symbols` for function declaration lookahead cases.

`gfc_match_data_decl` is the main declaration driver:

1. Parse `current_ts`.
2. Use/validate derived or class type availability.
3. Parse attributes into `current_attr` and `current_as`.
4. Loop over `variable_decl` for each entity.
5. On derived-type component failure, roll back newly added CLASS components and orphaned class container symbols.
6. Free temporary array specs, kind expressions, and PDT arg lists.

`variable_decl` parses one entity name, per-entity array spec, per-entity character length, Cray pointee special cases, optional old-style or modern initializer, pointer initializer, PDT component constraints, and then dispatches to `build_sym` for symbols or `build_struct` for components. `add_init_expr_to_sym` attaches initializers, handles character length propagation, parameter array rank/shape, implied-shape bounds, scalar-to-array parameter expansion, ISO C kind propagation, DATA conflicts, and SAVE implication.

### PDT Instantiation

`gfc_get_pdt_instance` builds or reuses concrete PDT symbols named from the template plus KIND parameter values. It walks template formal parameters, combines explicit/assumed/deferred specs with defaults, builds `type_param_spec_list`, substitutes expressions into component kind/length/array bounds/initializers, recursively instantiates PDT parent and component types, copies type-bound procedure metadata, and commits the instance symbol. Errors free temporary type parameter lists and generated names.

### Attributes, IMPLICIT, IMPORT, and BIND(C)

`match_attr_spec` scans comma-prefixed attribute specs until `::`, using a low-level keyword scanner. It collects duplicates first, validates context-sensitive restrictions, merges DIMENSION/CODIMENSION array specs, sets `current_attr`, sets `current_as`, and marks `colon_seen`.

`gfc_match_implicit_none` records `IMPLICIT NONE` policy, including F2018 `TYPE` and `EXTERNAL` spec lists. `gfc_match_implicit` parses one or more implicit specs while avoiding greedy kind/letter-range ambiguity. `gfc_match_import` implements F2003/F2008/F2018 import forms and mutates namespace import state plus local symtrees.

`gfc_match_bind_c` parses `BIND(C[, NAME=...])`, validates NAME as a scalar default-character constant and C identifier, honors `allow_binding_name`, stores labels either directly on a symbol or temporarily in `curr_binding_label`, and rejects NAME in abstract interfaces. `set_binding_label` supplies default lower-case binding labels when allowed. `verify_bind_c_sym` and `gfc_verify_c_interop_param` enforce or warn about C interoperable types, dummy argument restrictions, CHARACTER length rules, pointer/allocatable/optional/VALUE constraints, common block cases, BIND(C) function return shape/type restrictions, and private symbols with default binding labels.

### Procedure and Program Unit Matching

`gfc_match_prefix` accumulates `MODULE`, type spec, `ELEMENTAL`, `PURE`, `RECURSIVE`, and `IMPURE` prefixes into `current_attr`. `copy_prefix` applies those attributes, with special checks for separate module procedure declarations.

`get_proc_name` resolves or creates procedure symbols in parent/current namespaces, with special handling for module function ENTRY names, module procedure interface symbols, enclosed procedure conflicts, generic interface conflicts, and module procedure classification.

`gfc_match_function_decl` and `gfc_match_subroutine` parse prefixes, names, formal argument lists, optional suffixes, and BIND(C), set `gfc_new_block`, mark procedure attributes, and warn about intrinsic shadowing. `gfc_match_suffix` accepts `RESULT` and `BIND(C)` in either order. `add_hidden_procptr_result` creates or updates the hidden `ppr@` result symbol for procedure pointer function results.

`gfc_match_entry` validates ENTRY placement, creates entry symbols, parses argument lists and optional suffixes, handles BIND(C), adds global entries for top-level procedures, links the entry into `gfc_current_ns->entries`, and emits an `EXEC_ENTRY` statement node.

`gfc_match_procedure` dispatches by current parser state to ordinary procedure declarations, interface `PROCEDURE`, procedure pointer components, or type-bound procedure declarations. In this chunk, ordinary procedure declarations, interface procedures, and PPCs are defined; type-bound procedure matching continues through forward references not fully visible here.

### END Matching

`gfc_match_end` maps current compile state to the required END statement, normalizes CONTAINS/derived-contains/OpenMP-metadirective states, handles abbreviated module procedure END PROCEDURE, enforces when bare END is allowed, validates optional block names, processes enum cleanup (`set_enum_kind`, `gfc_free_enum_history`), delegates END INTERFACE and END TEAM details, and repairs half-created BLOCK namespaces when the matching END BLOCK was missing.

### Attribute Declaration Start

`attr_decl1` parses one identifier in an attribute declaration statement, resolves special function/interface names, parses allowed array specs for DIMENSION/CODIMENSION/ALLOCATABLE/POINTER/TARGET attributes, copies class container attributes when needed, applies `current_attr`, sets array specs, fixes Cray pointee specs, sets `FL_PROCEDURE` for external/intrinsic, rebuilds class symbols, and invokes `add_hidden_procptr_result`. The generic wrapper and statement-specific matchers are after this chunk.

## Dependencies

This chunk is tightly coupled to the rest of the Fortran front end:

- Symbol and namespace management: `gfc_get_symbol`, `gfc_get_sym_tree`, `gfc_find_symbol`, `gfc_find_symtree`, `gfc_new_symbol`, `gfc_new_symtree`, `gfc_commit_symbol(s)`, `gfc_undo_symbols`, `gfc_release_symbol`, `gfc_delete_symtree`.
- Attribute helpers: `gfc_add_*`, `gfc_copy_attr`, `gfc_missing_attr`, `gfc_add_flavor`, `gfc_add_type`, `gfc_add_procedure`, `gfc_add_function`, `gfc_add_subroutine`, `gfc_add_entry`.
- Expression parsing and resolution: `gfc_match_expr`, `gfc_match_init_expr`, `gfc_match_rvalue`, `gfc_simplify_expr`, `gfc_reduce_init_expr`, `gfc_resolve_expr`, `gfc_check_assign_symbol`, `gfc_traverse_expr`.
- Array and component helpers: `gfc_match_array_spec`, `gfc_set_array_spec`, `gfc_free_array_spec`, `spec_size`, `spec_dimen_size`, `gfc_add_component`, `gfc_find_component`, `gfc_free_component`, `gfc_build_class_symbol`.
- Parser state and diagnostics: `gfc_current_locus`, `gfc_current_ns`, `gfc_state_stack`, `gfc_current_state`, `gfc_current_block`, `gfc_match_*`, `gfc_error`, `gfc_error_now`, `gfc_notify_std`, `gfc_warning`, `gfc_syntax_error`.
- External option/target state: `flag_dec_structure`, `flag_dec_static`, `flag_cray_pointer`, `flag_short_enums`, `flag_unsigned`, kind defaults, ISO C binding kind metadata, warning flags, and standard mode flags.

## Risks and Fragile Areas

- Static parser temporaries (`current_ts`, `current_attr`, `current_as`, `curr_binding_label`, `saved_kind_expr`, PDT arg lists) require exact cleanup on all error paths. Several helpers explicitly free or reset state to avoid leaks or dangling charlen/class-container nodes.
- `gfc_match_data_decl` intentionally converts some `MATCH_ERROR` cases to `MATCH_NO` after `match_attr_spec` and uses custom component rollback. Changes here can affect parser recovery and follow-on diagnostics.
- Character length handling is delicate: duplicate declarations, initializer-driven lengths, array constructors, PDT parameterized lengths, and rejected declarations all touch namespace `cl_list`.
- PDT instance creation mutates symbols, components, type-bound procedure data, namespace refs, and actual arg lists recursively. It has many early exits where leaked or stale `type_param_spec_list` state is possible if altered carelessly.
- `BIND(C)` state is split between temporary globals and symbol fields because attributes can be parsed before entity names. `has_name_equals` and `num_idents_on_line` are semantic, not just syntactic.
- Procedure matching reuses names across parent/current namespaces and handles module procedures, entries, hidden procedure pointer results, generic interfaces, and RESULT variables. Small changes can introduce duplicate symbols or incorrect ownership.
- `gfc_match_end` repairs parser state for missing END BLOCK by directly changing namespace sibling links and `gfc_state_stack`; this is sensitive recovery logic.
- `set_enum_kind` only acts under `flag_short_enums`, but depends on `max_enum` and `enum_history` built elsewhere in enum parsing; incorrect cleanup affects later enum declarations.
- The low-level `match_attr_spec` scanner is not a general parser; keyword recognition depends on current locus movement and manual rollback.

## Unresolved Cross-Chunk References

- The generic attribute declaration subroutine begins immediately after line 9607; callers of `attr_decl1` and statement-level matchers for attributes are outside this chunk.
- `match_binding_attributes` and `match_procedure_in_type` are forward-declared here but their definitions are outside or later than this chunk; `match_ppc_decl` and `gfc_match_procedure` depend on them.
- Enum declaration and enumerator matching are not fully present in this chunk, although enum history cleanup and kind selection are visible.
- Derived type, STRUCTURE/UNION/MAP, and type-bound procedure parse routines are referenced through helpers such as `gfc_match_structure_decl`, `gfc_match_end_interface`, and `gfc_match_end_team`, but their full implementations are elsewhere.
- Resolution-time consumers of declarations, PDT instances, BIND(C) metadata, DATA lists, and procedure interfaces are outside this chunk, especially in resolver and symbol modules.


### chunk_487785c6445b_0002 lines 9608-13081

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

