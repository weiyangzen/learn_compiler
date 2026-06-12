# Research: sources/gcc/gcc/c-family/c-pretty-print.cc

## Purpose

`c-pretty-print.cc` provides the shared C/C++ pretty-printer for GCC trees. It turns declarations, types, expressions, statements, attributes, and some lowered internal forms into source-like text for diagnostics, dumps, and debugging, with special handling for C-family syntax and dialect quirks.

## Important APIs and Data Structures

- `class c_pretty_printer` methods implement a recursive-descent printer over GCC tree codes: `simple_type_specifier`, `type_id`, `declaration`, `expression`, `statement`, and many smaller grammar-level helpers.
- Printer helper functions such as `pp_c_whitespace`, `pp_c_type_cast`, `pp_c_specifier_qualifier_list`, `pp_c_parameter_type_list`, `pp_c_attributes_display`, `pp_c_string_literal`, and `pp_c_integer_constant` encapsulate reusable syntax fragments.
- `print_mem_ref` and `c_fold_indirect_ref_for_warn`: specialized logic for printing `MEM_REF`/`TARGET_MEM_REF` in a readable form rather than dumping raw internal structure.
- Public entry points `print_c_tree`, `debug_c_tree`, `pp_c_tree_decl_identifier`, `pp_c_function_target_version`, and `pp_c_function_target_clones`.
- The implementation relies on the `pretty_printer` base state: output stream, indentation, padding, newline behavior, and digit buffers.

## Control Flow

1. A `c_pretty_printer` instance is initialized with function pointers for type-specifier sequences, pointer operators, and parameter lists.
2. Callers enter through `print_c_tree`, `debug_c_tree`, or by invoking methods directly on a printer.
3. High-level methods dispatch recursively by `TREE_CODE`:
   - type printers walk pointer/function/array nesting and attributes,
   - declaration printers emit storage/function specifiers, declarators, and initializers,
   - expression printers route through precedence-specific helpers such as `multiplicative_expression`, `conditional_expression`, and `assignment_expression`,
   - statement printing handles a small set of structured statements directly and falls back to `dump_generic_node` for the rest.
4. Several internal forms are normalized to more readable source-like forms, such as:
   - complex constants printed as casts or compound literals,
   - `TARGET_EXPR` printed like a builtin memcpy-style initializer,
   - `MEM_REF` reconstructed as casts, indexing, component references, or byte-offset expressions,
   - `SSA_NAME` printed via its defining variable or RHS when possible.
5. Selftests under `CHECKING_P` verify that location wrappers do not leak into pretty-printed output.

## Dependencies

- Tree and pretty-print infrastructure from `c-pretty-print.h`, `tree-pretty-print.h`, and `pretty-print.h`.
- GCC semantic/type helpers from `stor-layout.h`, `attribs.h`, `langhooks.h`, and `tm.h`.
- GIMPLE and SSA support through `gimple-pretty-print.h`, `gimple.h`, `function.h`, and `basic-block.h`.
- Selftest support via `selftest.h`.

## Integration Points

- Used by diagnostics and debug helpers to present C-family trees in human-oriented text instead of raw internal dumps.
- Shared between C and C++ through virtual methods and configurable function pointers, with the C++ front end expected to derive and override syntax differences.
- Prints target multiversioning metadata (`target_version`, `target_clones`) for declarations that carry those attributes.
- Bridges tree-based front-end IR and later GIMPLE-ish internal forms well enough for late diagnostics to stay readable.

## Risks

- The printer intentionally handles many internal nodes that are not valid source syntax. Some output is diagnostic-oriented rather than reparseable C/C++.
- Coverage is selective. Unsupported tree codes fall back to `pp_unsupported_tree` or generic dumping, so new tree forms can degrade output quality without breaking builds.
- Behavior depends on global dialect state such as `flag_isoc99`, `c_dialect_cxx()`, and target multiversioning semantics.
- Complex printers like `print_mem_ref` and array/type declarator formatting are easy places for precedence or readability regressions.
- The file mixes tree-level and GIMPLE-level concepts; changes in later optimization IR can affect pretty-printed diagnostics unexpectedly.

## Test/Build Signals

- Local selftests exist under `CHECKING_P`: `c_pretty_print_cc_tests` currently verifies that location wrappers do not alter rendered output.
- `print_c_tree` and `debug_c_tree` provide direct debug/build signals by making tree rendering available on files or stderr.
- Many statement forms assert that `dump_flags == TDF_NONE`; unusual dump-flag combinations surface as internal errors rather than silent misrendering.
