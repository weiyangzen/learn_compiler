# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic_plugin_show_trees.cc

## Purpose
- Implements recursive expression-tree range dumping at the pre-genericize stage.
- It turns saved-tree structure into a sequence of human-checkable diagnostics.

## Important APIs/Data Structures
- Important APIs are `walk_tree`, `CAN_HAVE_RANGE_P`, `gcc_rich_location::add_expr`, `get_tree_code_name`, and recursive helper `show_tree`.
- `cb_walk_tree_fn` and `callback` locate `__show_tree` calls and recurse on the second argument expression.

## Control Flow
- `plugin_init` registers `callback` for `PLUGIN_PRE_GENERICIZE` and widens `max_width`.
- At callback time the plugin traverses `DECL_SAVED_TREE`, finds `__show_tree`, emits a diagnostic for the full expression, and recurses across tree operands.

## Dependencies
- Depends on tree-walk APIs, `gcc-rich-location.h`, and diagnostics rendering support.
- Assumes pre-generic trees still carry usable operand-level source ranges.

## Integration Points
- Direct producer for `diagnostic-test-show-trees-1.c`.
- Exists only to turn internal tree ranges into externally matchable diagnostics.

## Risks
- Tree operand ordering is internal and can shift across refactors.
- Failures can change both the number and kind of emitted diagnostics.

## Test/Build Signals
- Uses `PLUGIN_PRE_GENERICIZE` and `plugin_default_version_check`.
- Successful behavior appears as a recursive sequence of `inform` diagnostics over nested subexpressions.
