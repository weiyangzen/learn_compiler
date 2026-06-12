# Research: sources/gcc/gcc/fortran/dump-parse-tree.cc

## Purpose

`dump-parse-tree.cc` provides GNU Fortran's parse-tree and symbol dumping utilities, debugger helpers, global-symbol dumps, and C prototype/header emission for `BIND(C)` and external procedures. It turns front-end AST structures into textual Fortran-like diagnostics/debug output and converts selected Fortran declarations into C declarations.

## Important APIs and Data Structures

- `gfc_dump_parse_tree(gfc_namespace *, FILE *)` is the main parse-tree dump entry point. It sets the static `dumpfile` and dumps the namespace recursively.
- `gfc_debug_expr(gfc_expr *)`, `gfc_debug_code(gfc_code *)`, and overloaded `debug(...)` helpers print selected structures to `stderr` for debugger use.
- `gfc_traverse_user_op(gfc_namespace *, void (*)(gfc_user_op *))` traverses user-defined operator symtrees.
- `gfc_dump_c_prototypes(FILE *)` emits C prototypes and declarations for interoperable `BIND(C)` symbols.
- `gfc_dump_external_c_prototypes(FILE *)` emits discouraged compatibility prototypes for non-`BIND(C)` external procedures.
- `gfc_dump_global_symbols(FILE *)` dumps global symbol-table entries.
- Static display helpers include `show_expr`, `show_ref`, `show_array_ref`, `show_array_spec`, `show_typespec`, `show_attr`, `show_symbol`, `show_namespace`, `show_code`, `show_code_node`, `show_omp_clauses`, and `show_omp_node`.
- Static C prototype helpers include `get_c_type_name`, `write_decl`, `write_type`, `write_variable`, `write_formal_arglist`, `write_funptr_fcn`, `write_proc`, `write_interop_decl`, and `show_external_symbol`.
- File-level state includes `show_level` for indentation, `dumpfile` for output routing, and `seen_conflict` for external prototype conflict warnings.

The file traverses nearly every major Fortran front-end structure: `gfc_namespace`, `gfc_symbol`, `symbol_attribute`, `gfc_expr`, `gfc_ref`, `gfc_array_ref`, `gfc_array_spec`, `gfc_code`, I/O statement structs, OpenMP/OpenACC clause structs, `gfc_gsymbol`, `gfc_formal_arglist`, `gfc_component`, and type-bound procedure metadata.

## Control Flow

Parse-tree dumping starts in `gfc_dump_parse_tree`, which sets `dumpfile` and calls `show_namespace`. `show_namespace` prints implicit typing defaults, procedure name, common blocks, symbol tree entries, operator interfaces, equivalence chains, namespace-level OpenACC/OpenMP declarations, executable code, and contained namespaces. It temporarily switches `gfc_current_ns` while walking a namespace and restores it afterward.

Expression dumping flows through `show_expr`. It switches on `expr_type` to print constants, variables, array constructors, structure constructors, operators, function calls, component calls, conditionals, substrings, and `NULL()`. Recursive helpers print references, array sections, actual argument lists, constructors, and character constants.

Symbol dumping flows through `show_symtree` and `show_symbol`. `show_symbol` prints type spec, attributes, initial values, array specs, generic interfaces, result symbols, components, type-bound procedures, formal arguments, formal namespaces, PDT parameters, and namelist members. `show_attr` is a long formatter for `symbol_attribute` flags, including Fortran, OpenMP, OpenACC, PDT, procedure, storage, and association attributes.

Code dumping flows through `show_code`, which iterates linked `gfc_code` nodes and calls `show_code_node`. `show_code_node` switches on `c->op` and prints statements such as assignments, calls, branches, I/O, allocation, synchronization, blocks, `IF`, `SELECT`, `WHERE`, `FORALL`, `DO`, `DO CONCURRENT`, coarray statements, and OpenMP/OpenACC directives. Structured statements recursively dump nested `block` lists and restore indentation around nested regions.

OpenMP/OpenACC dumping is split between `show_omp_node`, `show_omp_clauses`, `show_omp_namelist`, `show_omp_assumes`, and `show_iterator`. `show_omp_node` maps `EXEC_OMP_*` and `EXEC_OACC_*` operations to directive names, emits clauses, then prints associated blocks or directive endings where applicable.

C prototype dumping starts in either `gfc_dump_c_prototypes` or `gfc_dump_external_c_prototypes`. Both abort if front-end errors are present. `gfc_dump_c_prototypes` may emit `#include <ISO_Fortran_binding.h>` if any `BIND(C)` formal argument uses assumed rank or assumed shape. It then writes interoperable derived types and global symbols. `gfc_dump_external_c_prototypes` writes a generated-header comment, traverses global symbols, and emits a C23 compatibility warning if dummy procedure signatures conflict.

## Dependencies

The file includes `config.h`, `system.h`, `coretypes.h`, `gfortran.h`, `constructor.h`, `version.h`, `parse.h`, `omp-api.h`, and `gomp-constants.h`.

It depends on front-end traversal and formatting helpers such as `gfc_traverse_symtree`, `gfc_traverse_ns`, `gfc_traverse_gsymbol`, `gfc_find_symbol`, `gfc_ascii_statement`, `gfc_code2string`, `gfc_op2string`, `gfc_basic_typename`, `gfc_typename`, `gfc_intent_string`, `gfc_compare_types`, `gfc_constructor_first`, `gfc_constructor_next`, `gfc_print_wide_char`, `gfc_get_errors`, and `gfc_error_now`. Numeric and character output uses GMP/MPFR/MPC values embedded in expressions. OpenMP interop output uses `omp_get_name_from_fr_id` and `GOMP_INTEROP_IFR_SEPARATOR`.

## Integration Points

- Developer/debug workflows call the `debug` overloads and `gfc_debug_expr`/`gfc_debug_code` from debuggers or ad hoc instrumentation.
- Compiler options that request parse-tree dumps route through `gfc_dump_parse_tree`.
- Options that request generated C prototypes for `BIND(C)` or external procedures route through `gfc_dump_c_prototypes` and `gfc_dump_external_c_prototypes`.
- Diagnostics and C-prototype conversion integrate with `error.cc` through `gfc_error_now` and `gfc_get_errors`.
- Character literal dumping integrates with `gfc_print_wide_char` from the diagnostics/error support code.
- OpenMP/OpenACC parsing and resolution feed this file via `gfc_omp_clauses`, namelists, assumptions, and `EXEC_OMP_*`/`EXEC_OACC_*` code nodes.

## Risks

- `dumpfile` and `show_level` are global file-local state. Nested or concurrent dumping would not be reentrant.
- `show_code_node` and `show_omp_node` rely on exhaustive `switch` coverage of many front-end enum values. Adding new `EXEC_*`, clause, expression, reference, type, or attribute values without updating this file causes internal errors or incomplete dumps.
- Many routines assume resolved, well-formed AST pointers. Dumping partially constructed or invalid trees can expose null dereferences unless individual cases guard them.
- C prototype generation is approximate for non-`BIND(C)` externals and intentionally warns that the feature is discouraged. Type conversion fallbacks can emit warnings or placeholder comments while also reporting front-end errors.
- `get_c_type_name` uses static storage for array-size postfix text, so callers must consume the returned strings immediately and avoid nested uses that overwrite `post_buffer`.
- OpenMP/OpenACC clause text is hand-maintained and easy to desynchronize from parser/resolver enum changes.

## Test and Build Signals

- Build signal: this file touches many front-end enum values and structures; adding enum constants elsewhere often creates compile-time or runtime `gcc_unreachable` pressure here.
- Parse-tree dump tests should compare representative output for expressions, derived types, PDTs, blocks, I/O statements, coarray statements, `DO CONCURRENT`, `WHERE`, `FORALL`, and nested contained namespaces.
- OpenMP/OpenACC dump tests should cover common clauses, reductions, maps, depend/doacross, allocators, interop `INIT`, assumptions, atomics, metadirectives, and directive blocks with endings.
- C prototype tests should cover interoperable variables, procedures, derived types, `c_ptr`, `c_funptr`, assumed-rank/assumed-shape descriptors requiring `ISO_Fortran_binding.h`, explicit arrays, character arguments, procedure dummy arguments, and external procedure fallbacks.
- Error-count tests should verify that prototype dumping is suppressed when existing front-end errors are present.
