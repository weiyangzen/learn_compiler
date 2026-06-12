# Research: sources/gcc/gcc/rust/rust-attribs.cc

## Purpose
Defines the Rust frontend's GCC attribute tables and handlers, primarily for builtin and backend-facing attributes such as `noreturn`, `const`, `pure`, `nonnull`, `nothrow`, and lightweight Rust-facing `cold`/`hot` markers.

## Important APIs/data structures
- `grs_langhook_common_attributes[]`: machine-independent attribute table in GNU attribute scope.
- `grs_langhook_gnu_attributes[]`: Rust-specific user attribute table for `cold` and `hot`.
- `grs_langhook_common_attribute_table` and `grs_langhook_gnu_attribute_table`: exported `scoped_attribute_specs` consumed by language hooks.
- Exclusion tables such as `attr_noreturn_exclusions`, `attr_returns_twice_exclusions`, `attr_cold_hot_exclusions`, and `attr_const_pure_exclusions`.
- Handler functions:
  - `handle_noreturn_attribute`
  - `handle_leaf_attribute`
  - `handle_const_attribute`
  - `handle_malloc_attribute`
  - `handle_pure_attribute`
  - `handle_novops_attribute`
  - `handle_nonnull_attribute`
  - `handle_nothrow_attribute`
  - `handle_type_generic_attribute`
  - `handle_transaction_pure_attribute`
  - `handle_returns_twice_attribute`
  - `handle_fnspec_attribute`
  - `handle_omp_declare_simd_attribute`
  - `handle_cold_attribute`
  - `handle_hot_attribute`

## Control flow
This file is largely table-driven. GCC consults the exported attribute tables from language hooks, then dispatches matching attributes into the handler functions.

Handlers fall into three categories:
- Tree mutation handlers: set GCC flags like `TREE_THIS_VOLATILE`, `TREE_READONLY`, `DECL_IS_MALLOC`, `DECL_PURE_P`, `DECL_IS_NOVOPS`, `TREE_NOTHROW`, or `DECL_IS_RETURNS_TWICE`.
- Validation handlers: verify node kinds or argument properties, warning and setting `*no_add_attrs = true` when the attribute is irrelevant for the target node.
- Assertion handlers: enforce structural invariants for attributes like `nonnull`, `type generic`, `transaction_pure`, and `fn spec`.

The `nonnull` path is the most involved: `get_nonnull_operand` parses each operand index, then `handle_nonnull_attribute` validates either full-prototype semantics for no-argument usage or pointer-parameter targeting for indexed usage.

## Dependencies
- Uses GCC core tree and attribute infrastructure: `tree.h`, `attribs.h`, `diagnostic.h`, `opts.h`, `varasm.h`, `fold-const.h`, `cgraph.h`, `target.h`, and related backend headers.
- Attribute tables are exported to `rust-lang.cc`, which wires them into `LANG_HOOKS_ATTRIBUTE_TABLE`.
- Warnings use GCC's generic `warning(OPT_Wattributes, ...)` path.

## Integration points
- `rust-lang.cc` references `grs_langhook_gnu_attribute_table` and `grs_langhook_common_attribute_table` to publish Rust attribute support to GCC.
- Backend/builtin declarations created elsewhere can attach these attributes and rely on the handlers to set tree flags correctly.
- The file mirrors patterns from the D frontend, so it acts as compatibility glue between Rust frontend needs and GCC attribute semantics.

## Risks
- Many handlers `gcc_assert` or `gcc_unreachable` on malformed internal usage, so a bad caller can turn attribute misuse into ICEs rather than user-facing diagnostics.
- `cold` and `hot` handlers only validate applicability and do not currently set additional backend flags, so the semantic effect may be intentionally narrow.
- Several exclusions and candidate attributes are commented out, suggesting incomplete parity with other frontends.
- The file focuses on builtin/backend attributes, not broader Rust attribute semantics; callers must not assume it handles general AST attribute checking.

## Test/build signals
- No selftests are embedded here.
- The presence of explicit warnings for misapplied attributes gives visible compiler behavior for integration tests.
- Attribute table exports are part of the language-hook build contract; missing symbols would fail linkage from `rust-lang.cc`.
