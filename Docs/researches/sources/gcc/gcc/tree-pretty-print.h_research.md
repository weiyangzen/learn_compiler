# Research: sources/gcc/gcc/tree-pretty-print.h

## Purpose

`tree-pretty-print.h` is the public interface for GCC's language-independent tree pretty-printing routines used inside the compiler proper. It centralizes declarations for expression, statement, declaration, OpenMP, and location printers, along with small helper macros used by implementations and callers.

## Important APIs/Data Structures

- Includes `pretty-print.h`, so it extends GCC's generic pretty-printer layer with tree-specific entry points.
- Macros:
  - `pp_unsupported_tree(PP, T)`
    - Emits a verbatim "not supported" message using the tree code name and current function name.
  - `pp_ti_abstract_origin(TI)`
    - Cast-based accessor into `TI->m_data`.
- Declared debug/public APIs:
  - `debug_generic_expr`
  - `debug_generic_stmt`
  - `debug_tree_chain`
  - `print_generic_decl`
  - `print_generic_stmt`
  - `print_generic_stmt_indented`
  - `print_generic_expr`
  - `print_generic_expr_to_str`
- Declared OpenMP helpers:
  - `dump_omp_clauses`
  - `dump_omp_atomic_memory_order`
  - `dump_omp_loop_non_rect_expr`
  - `print_omp_context_selector`
- Declared core engine hooks:
  - `dump_generic_node`
  - `print_declaration`
  - `op_code_prio`
  - `op_prio`
  - `op_symbol_code`
  - `pretty_print_string`
  - `print_call_name`
  - `pp_tree_identifier`
  - `dump_function_header`
  - `pp_double_int`
  - `dump_location`

## Control Flow

- As a header, this file does not execute logic itself; it defines the callable surface that other GCC components use.
- Typical usage flow implied by the declarations:
  - caller chooses a public entry point such as `print_generic_stmt` or `print_generic_expr`
  - implementation delegates to `dump_generic_node` or `print_declaration`
  - lower-level helpers format identifiers, operators, strings, locations, and OpenMP-specific fragments
- The default arguments on declarations such as `print_generic_stmt(FILE *, tree, dump_flags_t = TDF_NONE)` and `op_symbol_code(enum tree_code, dump_flags_t = TDF_NONE)` indicate the API is designed for convenient internal callers that often want default dump behavior.

## Dependencies

- Direct dependency:
  - `pretty-print.h`
- Implied type dependencies from the declarations:
  - `tree`
  - `dump_flags_t`
  - `pretty_printer`
  - `enum tree_code`
  - `enum omp_memory_order`
  - `double_int`
  - `location_t`
- The header assumes inclusion in compiler-internal contexts where those GCC core types are already available.

## Integration Points

- Serves as the contract between tree/diagnostic/dump clients and the implementation in `tree-pretty-print.cc`.
- Exposes both high-level convenience APIs (`print_generic_*`) and low-level building blocks (`dump_generic_node`, `pp_tree_identifier`, `op_prio`) for code that needs custom formatting.
- The OpenMP helper declarations make this header part of the formatting path for parallel IR and directive dumping, not just plain C-like tree expressions.
- The comment explicitly scopes it to "compilers proper" and not the driver or other programs, so it is an internal compiler API rather than a general-purpose library interface.

## Risks

- Header/implementation drift is the main maintenance risk. Adding a new helper in the `.cc` without declaring it here, or changing a signature here without matching the implementation, will break internal users or the build.
- `pp_ti_abstract_origin(TI)` is a raw cast macro, so misuse depends on caller discipline rather than type-safe encapsulation.
- The interface mixes stable high-level entry points with low-level printer internals; that makes it convenient, but it also increases coupling between clients and the implementation details of the pretty-printer.
- Default arguments in headers can hide overload/signature mismatches if declarations are copied or reintroduced elsewhere.

## Test/Build Signals

- The header itself provides compile-time integration signals:
  - declarations must match `tree-pretty-print.cc`
  - required GCC core types must be visible at include sites
- There are no runtime checks or local tests in the header.
- The presence of debug and dump-oriented APIs suggests that downstream dump-based tests and compiler debugging tools depend on this contract remaining stable enough to compile and link.
