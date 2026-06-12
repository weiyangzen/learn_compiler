# Research: sources/gcc/gcc/tree-ssa-strlen.h

## Purpose

`tree-ssa-strlen.h` declares the public interface for GCC's SSA string-length analysis helpers. It exposes queries and update helpers used by the tree-SSA strlen optimization pass and by neighboring diagnostics/formatting code that needs string-length facts, range information, or recognition of `strlen`-derived expressions.

## Important APIs and Data Structures

- Exported query helpers:
  - `is_strlen_related_p(tree, tree)` checks whether an expression is derived from the length of a given string source.
  - `get_range(tree, gimple *, wide_int[2], range_query * = NULL)` asks the active range engine for a simple min/max interval.
  - `use_in_zero_equality(tree, bool = true)` finds a zero-comparison use of an SSA result.
- Exported update/diagnostic helpers:
  - `maybe_diag_stxncpy_trunc(gimple_stmt_iterator, tree, tree, pointer_query * = NULL)` issues truncation diagnostics for bounded string-copy patterns.
  - `set_strlen_range(tree, wide_int, wide_int, tree = NULL_TREE)` installs range metadata for a value known to represent a string length, optionally bounded.
  - `get_range_strlen_dynamic(tree, gimple *, c_strlen_data *, pointer_query &)` computes dynamic string-length facts into the `c_strlen_data` accumulator.
- Forward declarations that define the contract surface:
  - `class pointer_query`
  - `class range_query`
  - `struct c_strlen_data`
- Cross-file internal hook:
  - `handle_printf_call(gimple_stmt_iterator *, pointer_query &)` is declared here for use inside the strlen pass even though the comment says it is defined in `gimple-ssa-sprintf.cc`.

## Control Flow

- This header contains no executable logic; its role is to define the callable surface consumed by the strlen pass implementation.
- A typical flow is:
  - callers derive or inspect string-length facts with `get_range`, `get_range_strlen_dynamic`, and `is_strlen_related_p`;
  - optimizers or warning paths update inferred result ranges with `set_strlen_range`;
  - bounded-copy diagnostics use `maybe_diag_stxncpy_trunc`;
  - string-compare simplification or warning code uses `use_in_zero_equality` to find equality-to-zero consumers.
- The explicit `pointer_query` and `range_query` parameters show that these APIs are designed to participate in SSA statement-local reasoning rather than being pure tree utilities.

## Dependencies

- GCC IR types appear directly in the signatures:
  - `tree`
  - `gimple`
  - `gimple_stmt_iterator`
  - `wide_int`
- Analysis dependencies are abstracted through forward declarations:
  - `pointer_query`
  - `range_query`
  - `c_strlen_data`
- The header also exposes a coupling to the printf-format analysis implementation through `handle_printf_call`.

## Integration Points

- Included by `tree-ssa-strlen.cc`, where these declarations are implemented and consumed by the main strlen pass.
- Intended for other GCC middle-end components that need string-length-aware diagnostics or range facts without depending on `tree-ssa-strlen.cc` internals.
- The `handle_printf_call` declaration is an explicit bridge between the strlen pass and format-string analysis code in another compilation unit.

## Risks

- The header exposes analysis entry points that depend on nontrivial GCC middle-end state (`pointer_query`, `range_query`, current statement context). Callers that pass the wrong statement or omit an appropriate query context can silently lose precision.
- The comment for `handle_printf_call` names another implementation file, so interface drift between this header and that external definition would break a cross-pass integration point.
- `set_strlen_range` and `get_range` operate on GCC range metadata; misuse can lead to stale or overly aggressive range assumptions that affect both optimizations and diagnostics.

## Test/Build Signals

- Build signal is straightforward: the header must remain consistent with the definitions in `tree-ssa-strlen.cc` and the external `handle_printf_call` implementation.
- Because the interface is analysis-oriented, practical validation comes from pass consumers:
  - strlen optimization paths using `set_strlen_range`
  - warning paths using `maybe_diag_stxncpy_trunc`
  - zero-comparison simplifications using `use_in_zero_equality`
- Signature mismatches would be caught at compile time; semantic regressions would surface indirectly through middle-end dump output and string optimization / warning tests.
