# Research: sources/babeltrace/include/babeltrace2/trace-ir/field-path.h

Source group: `group-000005-0aaab7e2bb78`
Grouped report: `Docs/researches/groups/group-000005-0aaab7e2bb78_research.md`

## `sources/babeltrace/include/babeltrace2/trace-ir/field-path.h`

Purpose: legacy MIP 0 linked-field descriptor API. A `bt_field_path` identifies how to reach a linked length/selector field from a scope root using positional items rather than names.

Important symbols/configuration:
- `bt_field_path_scope` mirrors the same four root scopes as field locations.
- A field path is read-only from the public API here: root scope, item count, item lookup, and refcount helpers.
- `bt_field_path_item_type` has three traversal operations:
  - `BT_FIELD_PATH_ITEM_TYPE_INDEX` for structure-member index or selected variant option field.
  - `BT_FIELD_PATH_ITEM_TYPE_CURRENT_ARRAY_ELEMENT`.
  - `BT_FIELD_PATH_ITEM_TYPE_CURRENT_OPTION_CONTENT`.
- `bt_field_path_item_get_type()` and `bt_field_path_item_index_get_index()` expose item payload.
- There is no public constructor in this header; paths appear to be produced internally and borrowed from field classes once those classes are anchored into event/stream schemas.

Dependencies:
- Includes `<stdint.h>` and `<babeltrace2/types.h>`.
- Runtime lookup relies on field APIs referenced in docs: structure, array, option, and variant borrows.
- Closely paired with `field-class.h`, which exposes the only documented consumers of `bt_field_path`.

Integration role:
- This is the MIP 0 mechanism behind linked dynamic arrays, options, and variants. The path becomes available only after the dependent field class is placed under one of the top-level stream/event structure scopes, because only then can Babeltrace compute the relative route to the linked field.
- It forms a compatibility layer that newer code should conceptually replace with `bt_field_location`.

Risks:
- Explicitly MIP 0 only; using it in MIP 1-era code is the wrong abstraction.
- Path items are positional, so structure member reordering changes meaning. This is less robust than `bt_field_location`.
- The lookup algorithm depends on the runtime field containing the dependent field, especially for `CURRENT_ARRAY_ELEMENT`; misuse in custom consumers can easily select the wrong element context.

Study notes:
- The contrast with `field-location.h` is the key takeaway: field paths are index-driven and runtime-context-sensitive, while field locations are name-driven and more expressive.
- When studying Babeltrace schema evolution, treat `field_path` as the old compatibility API and `field_location` as the forward-looking one.
