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
