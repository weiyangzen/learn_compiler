# Research: sources/gcc/gcc/fortran/symbol.cc

## Purpose
`sources/gcc/gcc/fortran/symbol.cc` is the central symbol-table and namespace-management implementation for the GCC Fortran front end. It owns symbol creation, lookup, implicit typing defaults, attribute validation, component/member namespaces for derived types, statement-label tracking, namespace traversal/freeing, procedure-interface copying, undo/commit support for parser backtracking, and several semantic helpers for derived types, polymorphism, and ISO C binding interoperability.

## Important APIs/Data Structures
- `gfc_namespace`: scope object carrying symbol trees, user operators, labels, default implicit types, contained namespaces, procedure metadata, common/equivalence state, OpenMP/OpenACC metadata, and reference counts.
- `gfc_symbol`: primary semantic node for variables, procedures, derived types, labels, etc. Important fields used here include `ts`, `attr`, `ns`, `formal_ns`, `formal`, `result`, `components`, `old_symbol`, `refs`, `gfc_new`, `mark`, `common_block`, and `module`.
- `gfc_symtree`: binary-tree entry mapping a name to a symbol, common block, or user operator. Core operations are `gfc_new_symtree`, `gfc_delete_symtree`, and `gfc_find_symtree`.
- `symbol_attribute`: dense bitfield-style descriptor for Fortran attributes. Validation is centralized in `gfc_check_conflict`, while mutation is routed through many `gfc_add_*` helpers.
- `gfc_undo_change_set`: per-checkpoint container recording changed symbols and tentative type-bound procedures so parser/resolution code can commit or roll back speculative work.
- Constant string tables such as `flavors`, `procedures`, `intents`, `access_types`, `ifsrc_types`, `save_status`, and `dtio_procs` provide stable textual encodings for dumps, diagnostics, and module I/O.
- Global state: `gfc_current_ns`, `gfc_global_ns_list`, `gfc_gsym_root`, `gfc_derived_types`, and `latest_undo_chgset`.

## Control Flow
- Implicit typing starts with `gfc_set_implicit_none`, `gfc_clear_new_implicit`, `gfc_add_new_implicit_range`, `gfc_merge_new_implicit`, and `gfc_get_default_type`. `gfc_set_default_type` applies the namespace default to untyped symbols, special-casing function selectors, character/class setup, and BIND(C) warnings.
- Function result normalization runs through `gfc_check_function_type`, which propagates implicit result typing back onto procedure symbols when appropriate.
- Attribute handling is staged. Callers set individual bits through `gfc_add_*` entry points, which typically call `check_used`, `duplicate_attr`, and `gfc_check_conflict`. `gfc_check_conflict` is the large policy gate that enforces standard-version-specific restrictions and cross-attribute exclusions.
- Type installation is done by `gfc_add_type`, which rejects illegal retagging, invalid procedure typing, and types on non-typable flavors.
- Interface and symbol cloning use `gfc_copy_attr`, `gfc_copy_dummy_sym`, and `gfc_copy_formal_args_intr`. These functions recreate dummy/result symbols, build fresh formal namespaces, and commit each copied symbol once validated.
- Derived-type member management uses `gfc_add_component`, `gfc_use_derived`, `gfc_find_component`, and fuzzy-lookup helpers. `gfc_use_derived` resolves incomplete local placeholders to host-visible definitions and rewrites namespace references when the parent definition wins.
- Namespace and symbol-table lifecycle starts with `gfc_get_namespace` and `gfc_new_symbol`, continues through lookup APIs like `gfc_get_sym_tree`, `gfc_get_symbol`, `gfc_get_ha_sym_tree`, and ends with `gfc_release_symbol`, `gfc_free_symbol`, `gfc_free_namespace`, `gfc_symbol_init_2`, and `gfc_symbol_done_2`.
- Parser backtracking is mediated by `gfc_save_symbol_data`, `gfc_drop_last_undo_checkpoint`, `gfc_restore_last_undo_checkpoint`, `gfc_undo_symbols`, `gfc_commit_symbols`, and `gfc_commit_symbol`. New symbols are tracked separately from modified symbols so rollback can delete tentative names or restore shallow-copied previous state.
- Later semantic helpers layer on top of the symbol system: `verify_bind_c_derived_type` checks C interoperability recursively; `gfc_get_typebound_proc` creates tentative TBP records; `gfc_get_derived_super_type`, `gfc_type_is_extension_of`, `gfc_pdt_is_instance_of`, and `gfc_type_compatible` answer polymorphism/extension questions; `gfc_get_procedure_ns` and `gfc_get_spec_ns` recover the correct specification/procedure scope for later semantic checks.

## Dependencies
- Front-end headers: `gfortran.h`, `parse.h`, `match.h`, and `constructor.h` define nearly all core semantic structures and helper APIs consumed here.
- Diagnostics: `diagnostic-core.h` plus helpers like `gfc_error`, `gfc_error_now`, `gfc_warning_now`, and `gfc_notify_std`.
- Parser state and resolution hooks: `gfc_current_state`, `gfc_state_stack`, `gfc_new_block`, `gfc_resolve_expr`, `gfc_find_sym_tree`, and `gfc_build_class_symbol`.
- Generic GCC support: `config.h`, `system.h`, `coretypes.h`, `options.h`, allocation helpers (`XCNEW`, `XALLOCAVEC`), vector helpers, and assertions.
- Numerous semantic utilities from elsewhere in the Fortran front end: array-spec copying/freeing, expression freeing, interface/formal-arg builders, derived-type comparison, module/interoperability helpers, and backend naming helpers such as `gfc_dt_upper_string`.

## Integration Points
- Parsing and matching phases depend on these routines to create symbols lazily, apply declarations, and undo speculative parses safely.
- Resolution and semantic analysis consume type-compatibility checks, procedure-namespace recovery, SAVE propagation (`gfc_save_all`), and BIND(C) validation.
- Module serialization/deserialization relies on the string tables and stable attribute/type encodings exported from this compilation unit.
- Derived-type handling links directly to constructor/component logic elsewhere in the front end and to backend field declarations through component metadata.
- OpenMP/OpenACC support is embedded into the same attribute-conflict machinery, so directive parsing feeds through ordinary symbol validation.

## Risks
- The file is a major shared choke point. Small changes to `gfc_check_conflict`, implicit typing, or undo handling can shift parser behavior globally across unrelated Fortran features.
- Undo restoration is intentionally shallow in places. The correctness of `restore_old_symbol` and `free_old_symbol` depends on precise ownership assumptions for arrays, values, formals, namelist tails, and common-block references.
- Namespace/symbol reference counting is subtle, especially for contained procedures, host association, and submodule procedure namespaces. `cyclic_reference_break_needed` encodes heuristic cycle-breaking rather than a full graph walk.
- `gfc_use_derived` rewrites symbol references when replacing incomplete local derived types with parent definitions. Any missed side list or cache can leave stale pointers.
- C interoperability checking emits a mix of hard errors and warnings depending on exact state and options, so callers must not assume a single failure mode.

## Test/Build Signals
- No local test directives live in this file, but the heavy use of `gcc_assert` and `gcc_checking_assert` indicates it is validated in checking builds.
- Inclusion of `options.h` and repeated `gfc_notify_std` / warning-option checks shows behavior is highly sensitive to compiler flags and standard-mode test coverage.
- The presence of parser checkpoint/rollback code implies regression tests should include ambiguous parses, host association, module/submodule procedure cases, and symbol-lifetime stress scenarios.
- Any build or test touching Fortran parsing, module I/O, BIND(C), derived types, OpenMP/OpenACC attributes, or procedure interfaces will exercise this unit indirectly.
