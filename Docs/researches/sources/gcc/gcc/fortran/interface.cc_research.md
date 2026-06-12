# Research: sources/gcc/gcc/fortran/interface.cc

## Purpose

`interface.cc` is the gfortran front-end's main implementation file for Fortran interface semantics. It handles:

- Parsing `INTERFACE`, `ABSTRACT INTERFACE`, generic-spec, and `END INTERFACE` statements.
- Representing and maintaining interface lists (`gfc_interface`) for generic names, intrinsic operators, user operators, DTIO entries, and nameless interfaces.
- Comparing dummy arguments, result characteristics, derived types, and full procedure interfaces to detect ambiguity or invalid overrides.
- Matching actual argument lists against formal dummy lists for procedure calls, procedure pointer component calls, generic resolution, and operator overloading.
- Extending unresolved operator expressions and assignments into calls to specific procedures or type-bound procedures.
- Validating type-bound overrides and user-defined derived-type I/O (DTIO) bindings.
- Synthesizing a provisional formal interface from actual arguments when an explicit interface is unavailable.

This file sits on the semantic-analysis path after parsing and during expression/call resolution. It is effectively the rule engine for "does this procedure/interface/operator binding legally match this usage?" in the Fortran front end.

## Important APIs and Data Structures

### Core state and list helpers

- `gfc_interface_info current_interface`
  Tracks the interface currently being parsed, including kind (`INTERFACE_GENERIC`, `INTERFACE_INTRINSIC_OP`, `INTERFACE_USER_OP`, `INTERFACE_DTIO`, `INTERFACE_ABSTRACT`, `INTERFACE_NAMELESS`), current symbol/user-op/operator, and namespace context.
- `gfc_interface`
  Singly linked list node used to store specific procedures that belong to a generic name, intrinsic operator, or user operator.
- `gfc_formal_arglist`
  Linked list of formal dummy arguments; can contain `sym == NULL` for alternate returns.
- `gfc_actual_arglist`
  Linked list of actual arguments used during call matching and reordering.
- `gfc_dummy_arg`
  Wrapper used to unify intrinsic and non-intrinsic dummy argument metadata access at the end of the file.

Key helper APIs:

- `gfc_free_interface`, `gfc_drop_interface_elements_before`
  Manage interface linked-list lifetime.
- `gfc_current_interface_head`, `gfc_set_current_interface_head`
  Abstract access to the current interface head regardless of whether it is stored in a namespace operator table, a symbol generic list, or a user-op list.
- `gfc_free_formal_arglist`
  Frees formal arglist nodes without freeing the owned symbols.

### Interface parsing

- `gfc_match_generic_spec`
  Parses generic-spec variants:
  - `assignment(=)`
  - `operator(<intrinsic-op>)`
  - `operator(.userop.)`
  - `read(formatted|unformatted)` / `write(formatted|unformatted)` for DTIO
  - bare generic names
  - nameless interfaces
- `gfc_match_interface`
  Enters interface parsing mode and initializes `current_interface`.
- `gfc_match_abstract_interface`
  Handles `ABSTRACT INTERFACE`.
- `gfc_match_end_interface`
  Verifies the closing form matches the opening interface context, including special equivalence handling for alternate operator spellings (`==` vs `.eq.`, etc.).

### Type and characteristic comparison

- `gfc_compare_derived_types`
  Deep structural comparison for derived types, with special handling for:
  - unlimited polymorphic types
  - anonymous `STRUCTURE`/`MAP`/`UNION`
  - module-origin equivalence
  - SEQUENCE, BIND(C), class descriptor, vtype, and PDT rules
- `gfc_compare_types`
  Compatibility-level type comparison, including BT_VOID escape hatches, ISO C binding special cases, class/unlimited polymorphic rules, union handling, and fallback to `gfc_type_compatible`.
- `gfc_check_dummy_characteristics`
  Strict dummy argument comparison for TKR and attributes such as `INTENT`, `OPTIONAL`, `ALLOCATABLE`, `POINTER`, `TARGET`, `ASYNCHRONOUS`, `CONTIGUOUS`, `VALUE`, `VOLATILE`, procedure interfaces, character length, shape, and corank.
- `gfc_check_result_characteristics`
  Strict function result comparison for type/rank, allocatable/pointer/contiguous/proc-pointer attributes, character length, and shape.
- `gfc_compare_interfaces`
  Top-level interface comparison entry point used for ambiguity checking, dummy procedure validation, and procedure pointer assignments.

Important internal helpers:

- `compare_components`, `compare_union_types`
- `compare_type`, `compare_type_characteristics`
- `compare_rank`, `compare_type_rank`, `compare_type_rank_if`
- `count_types_test`, `generic_correspondence`, `compare_ptr_alloc`

### Interface validation and namespace scans

- `gfc_check_operator_interface`
  Verifies operator overload legality against intrinsic operator semantics.
- `gfc_check_interfaces`
  Walks a namespace and validates generic interfaces, user operators, and intrinsic operator overloads.
- `gfc_add_interface`
  Adds a specific procedure to the current interface after duplicate checks.
- `gfc_check_new_interface`
  Rejects duplicate members before insertion.

Supporting validators:

- `check_interface0`
  Ensures all interface members are defined procedures of a consistent category and removes duplicate list nodes.
- `check_interface1`
  Checks ambiguity across interface members or across namespace layers.
- `check_sym_interfaces`, `check_uop_interfaces`
  Namespace walkers for generic names and user operators.
- `gfc_equivalent_op`
  Maps alternate relational operator spellings.

### Actual/formal argument matching

- `gfc_compare_actual_formal`
  Central argument matcher and rewriter. It:
  - resolves keywords
  - reorders actual arguments into formal order
  - inserts placeholders for missing optional arguments
  - validates `NULL()`, assumed-rank, assumed-type, class, pointer, allocatable, coarray, contiguity, procedure dummy, character length, element sequence, volatile/asynchronous, and ISO C binding rules
- `gfc_procedure_use`
  Applies interface checking to ordinary procedure calls; also diagnoses explicit-interface requirements.
- `gfc_ppc_use`
  Same idea for procedure pointer components.
- `gfc_arglist_matches_symbol`
  Lightweight predicate used during generic/operator resolution.
- `gfc_search_interface`
  Searches an interface list for the first specific that matches an actual arglist, with special handling for elemental preference and `NULL()` ambiguity.

Important internals:

- `compare_parameter`
- `compare_allocatable`, `compare_pointer`
- `argument_rank_mismatch`
- `maybe_dummy_array_arg`
- `get_sym_storage_size`, `get_expr_storage_size`
- `gfc_has_vector_subscript`
- `check_some_aliasing`, `check_intents`
- `lookup_arg_fuzzy`

### Operator and assignment extension

- `gfc_extend_expr`
  Converts unresolved overloaded operator expressions into either:
  - a type-bound procedure component call (`EXPR_COMPCALL`), or
  - a normal function call (`EXPR_FUNCTION`) selected from an operator interface.
- `gfc_extend_assign`
  Converts non-intrinsic assignments into either:
  - a type-bound component call (`EXEC_COMPCALL`), or
  - a specific assignment subroutine call (`EXEC_ASSIGN_CALL`).

Related helpers:

- `matching_typebound_op`
- `build_compcall_for_operator`
- `gfc_find_sym_in_symtree`

### Type-bound override and DTIO support

- `gfc_check_typebound_override`
  Checks override legality for non-generic type-bound procedures: deferred/non-overridable/access/pure/elemental/function-vs-subroutine/result/pass-position/name/argument characteristic constraints.
- `gfc_check_dtio_interfaces`
  Validates all DTIO bindings for a derived type.
- `gfc_find_typebound_dtio_proc`, `gfc_find_specific_dtio_proc`
  Resolve specific DTIO procedures across type-bound and generic lookup paths.
- `gfc_get_formal_from_actual_arglist`
  Builds an artificial interface from actual arguments for implicit-interface fallback cases.

## Control Flow

### 1. Interface parsing and list construction

When the parser sees an interface statement, `gfc_match_interface` calls `gfc_match_generic_spec` to classify the construct. It then populates `current_interface` with the relevant symbol, operator code, or user-op object. During parsing of member procedures, `gfc_add_interface` inserts each specific procedure into the correct linked list after calling `gfc_check_new_interface` to prevent duplicates. `gfc_match_end_interface` closes the construct and validates that the end marker matches the opening context, including renamed use-associated generics and equivalent relational operator spellings.

### 2. Namespace-wide post-parse validation

After symbols are loaded, `gfc_check_interfaces` traverses the namespace:

- `check_sym_interfaces` validates generic interfaces attached to symbols.
- `check_uop_interfaces` validates user-defined operators.
- A loop over `ns->op[...]` validates intrinsic operator overload lists.

Each list first passes through `check_interface0`, which ensures members are defined procedures and all belong to a consistent function/subroutine category, while also deduplicating repeated nodes. Then `check_interface1` compares each candidate pair via `gfc_compare_interfaces` to detect ambiguous overloads.

### 3. Type and interface comparison

Comparison is layered:

- `gfc_compare_types` handles broad type compatibility.
- `gfc_compare_derived_types` handles deep structural derived-type comparison.
- `gfc_check_dummy_characteristics` and `gfc_check_result_characteristics` enforce strict procedure interface characteristics.
- `gfc_compare_interfaces` orchestrates ambiguity checks and strict matching.

`gfc_compare_interfaces` has two modes:

- Generic ambiguity mode (`generic_flag != 0`): uses `count_types_test` and `generic_correspondence` to decide whether two specific interfaces are distinguishable.
- Strict non-generic mode: walks both formal arglists positionally and either compares full dummy characteristics or just type/rank, depending on `strict_flag`.

### 4. Call checking and actual argument normalization

`gfc_procedure_use` is the public entry point for procedure calls.

- If the callee has no explicit interface, it emits warnings/errors for cases that require one: keyword arguments, polymorphic arguments, assumed-type, `NULL()`, assumed-rank, lock/event types, pointer/allocatable functions, and similar constraints.
- If an explicit interface exists, it obtains the formal list and delegates to `gfc_compare_actual_formal`.

`gfc_compare_actual_formal` performs the heavy lifting:

- It maps keywords to formal positions, with fuzzy suggestions for misspellings.
- It records dummy associations in `associated_dummy`.
- It rejects illegal alternate-return combinations.
- It validates each actual/formal pair with `compare_parameter`.
- It performs post-validation checks such as size/shape compatibility, pointer/procedure-pointer restrictions, definability for `INTENT(OUT/INOUT)`, vector-subscript restrictions, and VOLATILE/ASYNCHRONOUS constraints.
- If successful, it rewrites the actual arglist into formal order and inserts placeholder nodes for omitted optional dummies.

After matching, `check_intents` enforces PURE/coindexed restrictions and `check_some_aliasing` warns about conflicting associations of the same actual argument.

### 5. Generic and operator resolution

Generic and operator lookup use `gfc_search_interface`, which iterates the interface list and calls `gfc_arglist_matches_symbol` on each candidate. Matching prefers:

- non-elemental specifics over elemental ones
- a single `NULL()`-compatible candidate, while diagnosing ambiguity if multiple specifics need `MOLD=`

For overloaded operators, `gfc_extend_expr` first constructs an actual arglist from the operator operands. It then:

- tries `matching_typebound_op` to find a type-bound operator on a derived/class operand
- if found, rewrites the expression into `EXPR_COMPCALL`
- otherwise searches user-op or intrinsic-operator interface lists with `gfc_search_interface`
- if a matching specific is found, rewrites the operator into a normal function call and resolves it

`gfc_extend_assign` performs the same strategy for defined assignment, first rejecting cases that should stay intrinsic.

### 6. Type-bound override and DTIO validation

`gfc_check_typebound_override` validates an overriding type-bound procedure against the overridden binding by checking:

- generic vs specific legality
- `NON_OVERRIDABLE`
- deferred status
- `PURE`, `ELEMENTAL`, and subroutine/function category
- result characteristics for functions
- accessibility
- dummy argument names, positions, and characteristics
- `PASS`/`NOPASS` consistency and passed-object position

DTIO validation flows through `gfc_check_dtio_interfaces`, which checks both type-bound and generic DTIO entries. `check_dtio_interface1` resolves the specific procedure, verifies the required dummy count, and validates each slot (`DTV`, `UNIT`, `IOTYPE`, `VLIST`, `IOSTAT`, `IOMSG`) with `check_dtio_arg_TKR_intent`.

## Dependencies

This file depends heavily on gfortran front-end infrastructure from the included headers:

- `gfortran.h`
  Core AST, symbol, type, namespace, diagnostics, and option structures.
- `match.h`
  Parser matching helpers such as `gfc_match`, `gfc_match_name`, `gfc_match_char`, `gfc_match_eos`.
- `arith.h`
  Expression and numeric helpers.
- GCC runtime/support headers: `config.h`, `system.h`, `coretypes.h`, `options.h`.

Major external APIs used throughout:

- Symbol and namespace management:
  - `gfc_get_symbol`, `gfc_find_symbol`, `gfc_find_sym_tree`, `gfc_find_symtree`
  - `gfc_traverse_ns`, `gfc_traverse_user_op`
  - `gfc_get_interface`, `gfc_get_uop`, `gfc_find_uop`
- Diagnostics and assertions:
  - `gfc_error`, `gfc_error_opt`, `gfc_warning`, `gfc_notify_std`, `gfc_notification_std`
  - `gcc_assert`, `gcc_unreachable`, `gfc_internal_error`
- Type/expression helpers:
  - `gfc_type_compatible`, `gfc_compare_array_spec`, `gfc_dep_compare_expr`
  - `gfc_expr_attr`, `gfc_is_coarray`, `gfc_is_coindexed`, `gfc_is_simply_contiguous`
  - `gfc_find_vtab`, `gfc_find_derived_vtab`
  - `gfc_copy_expr`, `gfc_subtract`, `gfc_free_expr`
- Type-bound lookup/resolution:
  - `gfc_find_typebound_proc`, `gfc_find_typebound_intrinsic_op`, `gfc_find_typebound_user_op`
  - `gfc_get_derived_super_type`, `gfc_resolve_symbol`, `gfc_resolve_expr`, `gfc_resolve_formal_arglist`
- Allocation and container helpers:
  - `XALLOCAVEC`, `XCNEWVEC`, `vec_push`
  - low-level `free`

## Integration Points

- Parser integration:
  `gfc_match_interface`, `gfc_match_abstract_interface`, and `gfc_match_end_interface` are parser callbacks for Fortran interface syntax.

- Semantic resolution:
  `gfc_check_interfaces`, `gfc_procedure_use`, `gfc_ppc_use`, `gfc_extend_expr`, and `gfc_extend_assign` are invoked during symbol/expression resolution and call checking.

- Namespace/operator tables:
  The file reads and mutates namespace operator lists (`ns->op[...]`), symbol generic lists (`sym->generic`), and user-op trees (`gfc_user_op`).

- Type-bound procedure machinery:
  The operator extension and DTIO logic bridge this file to derived-type/type-bound infrastructure by resolving inherited bindings, pass-object rules, and overridden specifics.

- Diagnostics pipeline:
  Many routines both compute legality and issue user-facing diagnostics; callers rely on this file not just for boolean answers but for standard-aware error selection.

- Implicit-interface fallback:
  `gfc_get_formal_from_actual_arglist` integrates with legacy/implicit-interface handling by fabricating a minimal dummy list when precise interface data is unavailable.

## Risks

- Ambiguity handling is intentionally incomplete in some paths.
  `gfc_extend_expr` and `gfc_extend_assign` contain TODO notes stating they still take the first matching interface instead of performing a full ambiguity check across all candidates.

- The file mixes validation with mutation.
  Functions like `gfc_compare_actual_formal` both diagnose mismatches and reorder/augment actual argument lists, which makes the control flow powerful but hard to reason about and easier to break with subtle regressions.

- Semantic special cases are dense and standard-version sensitive.
  The code branches on multiple Fortran revisions (`F2003`, `F2008`, `F2018`, `F2023`), GNU extensions, legacy mode, and TS29113/TS18508 behavior. Small edits can silently change accepted/rejected programs.

- Structural type comparison is recursive and exception-heavy.
  `gfc_compare_derived_types`, `compare_components`, and union/map special cases attempt to avoid recursion traps while still handling anonymous structures, class descriptors, and PDT/vtable cases. This is a fragile area for both correctness and stack-safety assumptions.

- Error behavior depends on diagnostics context.
  Several routines change behavior when `where == NULL`, when a dummy is artificial, or when warnings-vs-errors are controlled by options. That makes test expectations sensitive to call-site context.

- Implicit-interface synthesis is lossy by design.
  `gfc_get_formal_from_actual_arglist` fabricates only enough metadata for by-reference calls; any consumer that assumes a complete interface description would be unsafe.

- Namespace/name lookup can fall back to brute force.
  `gfc_find_sym_in_symtree` does a recursive tree walk when renaming prevents direct lookup, which is correct but hints at a structural mismatch between symbol ownership and lookup tables.

## Test/Build Signals

- Assertion and ICE signals:
  The file uses `gcc_assert`, `gcc_unreachable`, and `gfc_internal_error` in invariant-heavy paths. Those are strong indicators that malformed state here is expected to fail loudly during development builds.

- Rich user-facing diagnostics:
  The implementation emits many specific `gfc_error`, `gfc_error_opt`, and `gfc_warning` messages for:
  - operator/interface ambiguity
  - bad keyword arguments
  - type/rank/shape/character-length mismatches
  - pointer/allocatable/coarray restrictions
  - explicit-interface requirements
  - DTIO signature violations
  - override mismatches

  Those messages are good regression signals because many branches are distinguished only by their precise diagnostic wording.

- Standard-gated behavior:
  Calls to `gfc_notify_std`, `gfc_notification_std`, and checks against `gfc_option.allow_std`/warning options show that tests should cover the same source under different `-std` and warning configurations.

- Mutation-sensitive behavior:
  Because successful matching reorders actual arguments and inserts absent optionals, tests should verify both acceptance/rejection and downstream behavior after rewriting, especially for generic resolution and keyword arguments.

- No local build/test executed:
  This research was derived from static inspection of `sources/gcc/gcc/fortran/interface.cc` only. No GCC or gfortran build/test run was performed in this task.
