# Research: sources/babeltrace/include/babeltrace2/value.h

Source group: `group-000006-fadfb45de6bf`
Grouped report: `Docs/researches/groups/group-000006-fadfb45de6bf_research.md`

## `sources/babeltrace/include/babeltrace2/value.h`
- Purpose: Generic JSON-like value system used independently and as the metadata/user-attributes substrate across the API.
- Important symbols/configuration: Opaque `bt_value`; type enum `bt_value_type` with inheritance encoded as bit flags; inline type predicates; singleton `bt_value_null`; creation/set/get APIs for scalar types; array/map mutation and traversal APIs; deep copy and equality; refcount macros.
- Dependencies: Includes `<stdint.h>`, `<stddef.h>`, and `babeltrace2/types.h`.
- Integration role: Shared structured-data format for component parameters, query parameters, trace IR user attributes, and map/array-style metadata.
- Risks: Null value is not `NULL`; callers must distinguish “missing entry” (`NULL`) from “entry exists with null value” (`bt_value_null`). Array/map mutation forbids recursive self-containment. Many borrow APIs return pointers valid only until the container is modified. Iteration callbacks must not mutate the iterated map. Type inheritance uses bitmasks, so equality checks and `bt_value_type_is()` serve different purposes.
- Study notes: This header defines one of the most reusable sub-APIs in the repository. The bitmask-based type hierarchy is subtle but important: “integer” is abstract and only meaningful through `bt_value_type_is()`.
