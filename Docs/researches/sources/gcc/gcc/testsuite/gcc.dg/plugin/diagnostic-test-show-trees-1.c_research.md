# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic-test-show-trees-1.c

## Purpose
- Supplies one nested arithmetic expression for recursive tree-range dumping.
- Acts as the source-side counterpart to `diagnostic_plugin_show_trees.cc`.

## Important APIs/Data Structures
- Defines `extern void __show_tree (int dummy, ...);` so an arbitrary expression can be passed through varargs.
- The important payload is the quadratic-formula expression and the many multiline caret expectations under it.

## Control Flow
- During `PLUGIN_PRE_GENERICIZE`, the plugin walks the saved tree, finds `__show_tree`, and recursively emits diagnostics for the full expression and its subexpressions.
- DejaGnu matches the resulting sequence of multiline caret spans in recursion order.

## Dependencies
- Depends on `diagnostic_plugin_show_trees.cc` and caret rendering from `-fdiagnostics-show-caret`.
- Uses `sqrt` only to create a function-call node inside the tree; nothing is linked or executed.

## Integration Points
- Direct consumer of `diagnostic_plugin_show_trees.cc`.
- All checking is inline through multiline output blocks.

## Risks
- Tree operand ordering is an internal GCC detail, so recursive emission order can shift across refactors.
- The file covers one expression shape only.

## Test/Build Signals
- Compiled with `-O -fdiagnostics-show-caret`.
- Success requires the plugin to print the top-level division and each nested subexpression range in the exact expected order.
