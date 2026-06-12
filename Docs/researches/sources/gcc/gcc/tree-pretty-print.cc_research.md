# Research: sources/gcc/gcc/tree-pretty-print.cc

## Purpose

`tree-pretty-print.cc` is GCC's language-independent pretty-printer for GENERIC trees, with additional support for GIMPLE-oriented spellings, OpenMP/OpenACC constructs, declarations, locations, and debugging helpers. It converts tree nodes into readable C-like text for dumps, diagnostics, and developer debugging, while preserving enough structural detail to inspect lowered or internal IR forms.

## Important APIs/Data Structures

- Global printer state:
  - `static pretty_printer *tree_pp`
  - lazily initialized by `maybe_init_pretty_print(FILE *)`
- Public/debug entry points:
  - `debug_generic_expr`
  - `debug_generic_stmt`
  - `debug_tree_chain`
  - `print_generic_decl`
  - `print_generic_stmt`
  - `print_generic_stmt_indented`
  - `print_generic_expr`
  - `print_generic_expr_to_str`
- Core recursive engine:
  - `dump_generic_node(pretty_printer *, tree, int, dump_flags_t, bool)`
  - `print_declaration(pretty_printer *, tree, int, dump_flags_t)`
- Formatting helpers:
  - `dump_decl_name`
  - `dump_function_name`
  - `dump_function_declaration`
  - `dump_array_domain`
  - `dump_mem_ref`
  - `newline_and_indent`
  - `pretty_print_string`
  - `pp_tree_identifier`
  - `dump_location`
  - `dump_function_header`
  - `pp_double_int`
- Operator modeling:
  - `op_code_prio`
  - `op_prio`
  - `op_symbol_code`
  - `op_symbol`
- OpenMP/OpenACC-specialized printers:
  - `dump_omp_clause`
  - `dump_omp_clauses`
  - `dump_omp_atomic_memory_order`
  - `dump_omp_loop_non_rect_expr`
  - `dump_omp_context_selector`
  - `print_omp_context_selector`
- Local fallback:
  - `do_niy` prints unknown or not-yet-implemented tree forms.

## Control Flow

- Front-door usage starts from one of the public print helpers.
  - `print_generic_decl` calls `print_declaration`.
  - `print_generic_stmt` and `print_generic_expr` call `dump_generic_node`.
  - `print_generic_expr_to_str` uses a stack-local `pretty_printer` and returns duplicated text.
  - The debug helpers print to `stderr`.
- All file-based entry points first call `maybe_init_pretty_print(FILE *)`.
  - This lazily creates the shared `tree_pp`, marks it as needing newlines, disables identifier translation by default, and retargets its output stream.
- `dump_generic_node` is the main dispatcher.
  - It performs generic preamble handling such as statement address output and source-location dumping based on `dump_flags_t`.
  - It switches on `TREE_CODE(node)` and prints the node recursively according to its syntactic category.
  - It uses precedence helpers (`op_prio`, `op_code_prio`) to insert parentheses only where required to preserve semantics.
  - It appends semicolons automatically when `is_stmt` is true and the printed form is expression-like.
- The recursive cases span most of GCC's tree surface:
  - base nodes like identifiers, lists, vectors, constants, declarations, types
  - memory/reference nodes such as `MEM_REF`, `TARGET_MEM_REF`, `COMPONENT_REF`, `ARRAY_REF`
  - expressions like arithmetic, comparisons, conversions, calls, conditionals, compound expressions
  - statement-like forms such as `STATEMENT_LIST`, `BIND_EXPR`, `COND_EXPR`, `SWITCH`, exception nodes
  - parallel constructs including OpenMP and OpenACC directives, clauses, loops, metadirectives, and context selectors
- OpenMP/OpenACC handling is factored but still flows through `dump_generic_node`.
  - Clause nodes are printed by `dump_omp_clause` and chained by `dump_omp_clauses`.
  - Loop forms use `dump_omp_loop_non_rect_expr` for non-rectangular iterator expressions.
  - Context selectors are formatted by the internal `dump_omp_context_selector`, with `print_omp_context_selector` as the file-based wrapper.
- `print_declaration` is the declaration-side counterpart to `dump_generic_node`.
  - It prints storage-class qualifiers, type, declarator shape, array dimensions, function signatures, register bindings, and optional initializers/value expressions.
- `do_niy` serves as the graceful failure path.
  - For unknown codes, it prints the tree code name and recursively dumps operands when possible rather than silently failing.

## Dependencies

- GCC core IR and type system:
  - `tree.h`, `rtl.h`, `coretypes.h`, `backend.h`
- Printing and dump infrastructure:
  - `tree-pretty-print.h`, `dumpfile.h`, `pretty_printer`
- Language and declaration hooks:
  - `langhooks.h`, `cgraph.h`, `stor-layout.h`
- OpenMP/OpenACC and internal function metadata:
  - `gomp-constants.h`, `omp-general.h`, `internal-fn.h`
- Additional tree support:
  - `tree-iterator.h`, `gimple.h`, `fold-const.h`

## Integration Points

- This file is the implementation behind the API declared in `tree-pretty-print.h`.
- It is used by GCC diagnostics and dump machinery; the file explicitly warns that it runs under the default tree printer used by diagnostics and must avoid `pp_printf` because that path is not reentrant.
- It integrates with language hooks for user-facing function names via `lang_hooks.decl_printable_name`.
- It reads many `dump_flags_t` knobs to adapt output for GIMPLE dumps, compare-debug mode, alias info, UIDs, locations, statement addresses, and slim dumps.
- It provides specialized formatting for OpenMP/OpenACC IR nodes, making it a shared visualization layer for both front-end syntax-like output and lowered middle-end forms.

## Risks

- The file is a large monolithic switch over tree codes. Missing a new tree code or printing it with the wrong precedence can produce misleading dumps rather than hard failures.
- Reentrancy is a documented concern. The shared global `tree_pp` and explicit `#pragma GCC poison pp_printf` indicate the code relies on careful usage patterns inside GCC diagnostics.
- Many formatting branches depend on subtle flag combinations (`TDF_GIMPLE`, `TDF_SLIM`, `TDF_NOUID`, `TDF_COMPARE_DEBUG`, `TDF_ALIAS`). Regressions can change dump stability, compare-debug behavior, or readability without affecting compilation correctness.
- The file contains known incomplete areas:
  - `do_niy`
  - `OFFSET_TYPE` / `LANG_TYPE` / various `NIY` cases
  - comments in `print_struct_decl` about incomplete cycle handling
- Because dumps are used for debugging and tests, even purely textual changes can have broad golden-file impact.

## Test/Build Signals

- Built-in debug entry points (`debug_generic_expr`, `debug_generic_stmt`, `debug_tree_chain`) are direct observability hooks for developers.
- The file emits deterministic text for many flags, which makes it a likely source of dump-based regression tests even though no tests are embedded here.
- `debug_tree_chain` includes cycle detection with `hash_set<tree> seen`, showing defensive behavior for malformed or cyclic chains.
- The file has explicit compile-time hygiene checks:
  - `#pragma GCC poison pp_printf`
  - diagnostic pragmas around intentional format behavior
- `gcc_assert` and `gcc_unreachable` appear in specialized printers, especially in OpenMP clause and memory-order handling, so invalid internal states fail loudly in checking builds.
