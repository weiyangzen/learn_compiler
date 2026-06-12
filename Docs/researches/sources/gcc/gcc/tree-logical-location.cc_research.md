# Research: sources/gcc/gcc/tree-logical-location.cc

## Purpose
`tree-logical-location.cc` adapts GCC `tree` declaration/type nodes to the diagnostics subsystem's logical-location model. Its job is not optimization or IR rewriting; it provides names, kinds, and parent relationships so diagnostics and path output can describe entities like functions, variables, parameters, namespaces, and types in a structured way.

## Important APIs and Data Structures
The file implements `tree_logical_location_manager`, a subclass of `diagnostics::logical_locations::manager`. The key methods are:
- `dump`
- `get_short_name`
- `get_name_with_scope`
- `get_internal_name`
- `get_kind`
- `get_name_for_path_output`
- `get_parent`

There is also a local helper, `assert_valid_tree`, which constrains keys to non-null `DECL_P` or `TYPE_P` nodes that are not `TRANSLATION_UNIT_DECL`.

The implementation relies on `label_text` values for borrowed string ownership and on the `kind` enum from the diagnostics subsystem.

## Control Flow
Each query method follows the same shape:
1. Convert the generic logical-location key back to a `tree`.
2. Assert that the tree is a supported node kind.
3. Branch on declaration-vs-type and sometimes on specific `TREE_CODE`.

Notable behavior:
- `get_short_name` and `get_name_with_scope` delegate printable declaration formatting to `lang_hooks.decl_printable_name`, using different verbosity flags.
- `get_internal_name` prefers `DECL_ASSEMBLER_NAME` when present and skips namespace decls.
- `get_kind` maps specific tree codes like `FUNCTION_DECL`, `PARM_DECL`, `VAR_DECL`, `NAMESPACE_DECL`, and `RECORD_TYPE` into diagnostics kinds, falling back to `unknown`.
- `get_name_for_path_output` emits printable names suitable for path diagnostics and uses a localized `"<anonymous>"` placeholder.
- `get_parent` climbs through `DECL_CONTEXT` or `TYPE_CONTEXT`, but intentionally stops at translation units.

## Dependencies
This file depends on `tree.h`, `langhooks.h`, `pretty-print.h`, `intl.h`, and the diagnostics support headers, especially `diagnostics/logical-locations.h` and `diagnostics/dumping.h`. The reliance on `lang_hooks` means language front ends influence the naming behavior seen by the diagnostics layer.

## Integration Points
The main integration point is the diagnostics subsystem. Any diagnostic feature that wants hierarchical names or logical scopes for tree-backed entities can use this manager. Because it converts front-end/tree metadata into language-sensitive labels, it bridges language hooks and generic diagnostic presentation.

## Risks
The file explicitly notes that there is no GC integration for keys, so key instances must be short-lived. That is the main lifetime hazard. The type coverage is also intentionally narrow: many tree codes collapse to `kind::unknown`, and type naming is sparse compared to decl naming. The `get_internal_name` path also contains a `FIXME` around namespaces, which suggests known incompleteness.

## Test and Build Signals
There is no pass registration here. Signals come from assertions, dump support, and dependency on shared diagnostics abstractions. Failures would likely appear as poor diagnostic labeling, missing scope names, or invalid logical-location trees during compiler diagnostics tests rather than optimization regressions.
