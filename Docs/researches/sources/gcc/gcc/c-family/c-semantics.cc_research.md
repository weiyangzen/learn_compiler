# Research: sources/gcc/gcc/c-family/c-semantics.cc

## Purpose

`c-semantics.cc` contains a small set of shared semantic-construction helpers used by the C front end when building GENERIC trees. Its focus is statement-list management, generic statement construction with preserved source locations and side effects, and construction of `__real` / `__imag` expressions.

## Important APIs and Data Structures

- `push_stmt_list()` and `pop_stmt_list(tree)`: stack-oriented helpers for constructing nested `STATEMENT_LIST` trees.
- `build_stmt(location_t, enum tree_code, ...)`: varargs helper that creates a non-variably-sized tree node, stamps it with `void_type_node` and source location, and propagates side-effect bits from operands.
- `build_real_imag_expr(location_t, enum tree_code, tree)`: shared constructor for `REALPART_EXPR` and `IMAGPART_EXPR`.
- `only_debug_stmts_after_p(tree_stmt_iterator)`: local helper used by `pop_stmt_list` to preserve consistent `TREE_SIDE_EFFECTS` when lists contain mostly debug statements.
- The code relies on the external `stmt_list_stack` and `tree_stmt_iterator` APIs rather than owning its own container types.

## Control Flow

1. `push_stmt_list` allocates a fresh statement list and pushes it onto `stmt_list_stack`.
2. Front-end parsing can append statements to the current list through other machinery.
3. `pop_stmt_list` unwinds the stack back to the requested list, propagates the “has label” bit to its parent, and then simplifies the list:
   - returns the original list if empty,
   - unwraps a single contained statement,
   - folds a leading `DEBUG_BEGIN_STMT` into a nested list when that shape occurs,
   - recalculates `TREE_SIDE_EFFECTS` when only debug statements remain.
4. `build_stmt` creates a node of the requested tree code, copies each operand from varargs, and marks the result as side-effecting if any non-type operand has side effects.
5. `build_real_imag_expr` handles three cases:
   - complex inputs become direct `REALPART_EXPR`/`IMAGPART_EXPR`,
   - scalar numeric inputs leave `__real` as identity and lower `__imag` to an omitted-zero form,
   - other inputs trigger `error_at` and return `error_mark_node`.

## Dependencies

- Shared C front-end types and globals from `c-common.h`.
- Statement-list iteration and mutation utilities from `tree-iterator.h`.
- Core tree constructors such as `alloc_stmt_list`, `make_node`, `build1`, and `omit_one_operand_loc`.

## Integration Points

- Used by parser and semantic code that needs to accumulate statements before packaging them into larger constructs.
- Supplies normalized statement nodes and `__real`/`__imag` expressions that later pretty-printing, optimization, and diagnostics consume as ordinary tree nodes.
- Encodes front-end cleanup/debug-statement behavior centrally so individual parsers do not need to duplicate the logic.

## Risks

- `pop_stmt_list` assumes disciplined stack usage. Popping the wrong sentinel list would unwind extra nesting and corrupt statement assembly.
- The simplification logic is subtle around debug statements; changing it can affect debug info or side-effect tracking without affecting ordinary code generation immediately.
- `build_stmt` is varargs-based and explicitly disallows variably sized tree codes, so misuse is easy to write and hard to type-check.
- `build_real_imag_expr` only handles complex and scalar numeric types; any future extension to additional type categories would need explicit support.

## Test/Build Signals

- The file contains no local selftests.
- Its visible signals are structural: later compiler phases receive simplified statement lists and correctly located expressions.
- Invalid `__real` / `__imag` usage produces an immediate `error_at`, which is the main direct user-facing validation path in this file.
