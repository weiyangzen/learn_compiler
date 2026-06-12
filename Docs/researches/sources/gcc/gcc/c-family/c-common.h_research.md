# Research: sources/gcc/gcc/c-family/c-common.h

## Purpose

`c-common.h` is the main shared interface for GCC’s C-family front ends. It centralizes keyword and dialect metadata, exported global nodes, tree accessor macros for C-family specific AST nodes, statement-building state, common option flags, and a large set of front-end service declarations used by parsing, semantic analysis, builtins, diagnostics, OpenMP handling, dumping, genericization, and preprocessing.

## Important APIs/data structures

- `enum rid`: master identifier for reserved words across C, C++, and Objective-C, including language extensions and dialect-gated keywords.
- `struct c_common_identifier`: extends identifier storage with an embedded `cpp_hashnode`, tying front-end identifiers to libcpp tokens.
- `struct c_common_resword`: reserved-word table row with `word`, `rid`, and a `disable` bitmask.
- Disable-mask constants such as `D_CONLY`, `D_CXXONLY`, `D_C23`, `D_CXX20`, `D_CXX_MODULES`, and related composites control keyword availability by language mode.
- `enum c_tree_index` and `c_global_trees[]`: index and storage for globally shared type/value nodes like `char8_type_node`, `wchar_type_node`, `intmax_type_node`, `truthvalue_type_node`, and string-related types.
- `struct stmt_tree_s` and `struct c_language_function`: per-function statement-list construction state and local typedef tracking.
- Tree accessor macros define the public contract for nodes declared in `c-common.def`, including:
- `C_MAYBE_CONST_EXPR_PRE/EXPR/INT_OPERANDS/NON_CONST`
- `DECL_C_BIT_FIELD`
- `WHILE_*`, `DO_*`, `FOR_*`, `BREAK_NAME`, `CONTINUE_NAME`, `SWITCH_STMT_*`
- `USERDEF_LITERAL_*`
- Major exported entry points include `c_fully_fold`, `build_stmt`, `build_unary_op`, `build_binary_op`, `c_cpp_builtins`, `c_dump_tree`, `c_genericize`, `c_gimplify_expr`, and many diagnostic and attribute helpers.

## Control flow

This header mostly defines contracts rather than implementing logic, but it shapes control flow in the rest of the front end:

1. Lexing/preprocessing uses `enum rid`, reserved-word tables, and identifier helpers to classify tokens by dialect.
2. Parsing uses statement-list helpers and tree accessor macros to build front-end specific trees with stable operand layouts.
3. Semantic analysis and folding use declarations such as `c_fully_fold`, conversion helpers, format checking hooks, and warning routines.
4. Lowering and output stages call hooks declared here for genericization, gimplification, tree dumping, and builtin macro registration.

## Dependencies

- Includes core GCC infrastructure: `splay-tree.h`, `cpplib.h`, `alias.h`, `tree.h`, `fold-const.h`, and `wide-int-bitmask.h`.
- Must be included before `diagnostic-core.h`; the header enforces this because C-family diagnostic format extensions need to be visible first.
- Depends on GC-aware container and node types (`GTY`, `vec<tree, va_gc>`, `tree`, `location_t`, `machine_mode`, `cpp_reader`).
- Bridges to many subsystems: libcpp, tree folding, option handling, OpenMP/OpenACC support, precompiled headers, diagnostics, and backend-facing type queries.

## Integration points

- `c-cppbuiltin.cc` relies on declarations such as `builtin_define_with_value`, `builtin_define_type_sizeof`, `c_cpp_builtins`, dialect flags, and global type nodes.
- `c-dump.cc` uses loop/switch/bit-field accessor macros and exports `c_dump_tree` declared here.
- Parsers, semantic analyzers, and genericizers across C, C++, and Objective-C use the keyword tables, tree layout macros, and service declarations from this header.
- The keyword disable masks integrate with reserved-word tables defined elsewhere to make dialect changes mostly data-driven.
- OpenMP/OpenACC parsing and semantic code integrates through the many `c_finish_omp_*`, `c_omp_*`, and directive metadata declarations.

## Risks

- The header is a high-fanout dependency surface: small signature or macro-layout changes can trigger wide rebuilds and subtle cross-language regressions.
- Tree accessor macros encode operand positions and language flags manually; mismatches with definitions in `c-common.def` can silently corrupt front-end behavior.
- `enum rid` ordering matters for range checks like `OBJC_IS_AT_KEYWORD` and contiguous feature ranges, so inserting values carelessly can break keyword classification.
- The file mixes C, C++, Objective-C, OpenMP, and builtin infrastructure in one interface. That centralization helps reuse but raises coupling and maintenance cost.
- Many exported globals and flags are mutable process-wide state, which makes initialization order and option interactions important during front-end startup.

## Test/build signals

- This header is exercised indirectly by nearly every C-family front-end build, so bootstrap or compile failures are immediate signals after interface changes.
- Parser and diagnostics tests are especially relevant for `rid` handling, dialect masks, and statement-node accessor correctness.
- Tree-dump tests, constant-expression tests, builtin/preprocessor tests, and OpenMP tests all validate distinct slices of the contracts declared here.
- Because the file is declarative and high fanout, regression signals often appear in downstream implementation files rather than in the header itself.
