# Research: sources/babeltrace/include/babeltrace2/trace-ir/field.h

Source group: `group-000006-fadfb45de6bf`
Grouped report: `Docs/researches/groups/group-000006-fadfb45de6bf_research.md`

## `sources/babeltrace/include/babeltrace2/trace-ir/field.h`
- Purpose: Public trace IR field API. Defines the runtime container model for event/packet data and the accessor/mutator surface for all field kinds.
- Important symbols/configuration: Opaque `bt_field`; type/class queries `bt_field_get_class_type()`, `bt_field_borrow_class*()`; per-kind setters/getters for bool, bit array, signed/unsigned integer, enumeration label lookup, real, string, BLOB, array, structure, option, and variant fields; multiple status enums mirror generic `__BT_FUNC_STATUS_*`; MIP-gated APIs are marked with `@bt_since{1}` and `@bt_pre_field_with_mip{..., 1}`.
- Dependencies: Includes `<stdint.h>` and `babeltrace2/types.h`; many APIs explicitly depend on field-class APIs and event/packet borrow APIs referenced in docs.
- Integration role: This is the value-manipulation layer for instantiated trace data. Stream/packet/event objects expose root fields; callers walk/modify nested data through this header.
- Risks: Many APIs are stateful and order-sensitive: dynamic arrays/BLOBs need length set first; options/variants need selection state first; string append requires prior initialization/clear; returned pointers are borrowed and often invalidated on modification; many setters require “hot” (mutable, unfrozen) objects; integer writes must respect field-class ranges.
- Study notes: The file documents the conceptual inheritance hierarchy even though all concrete objects use the same `bt_field` C type. Pay attention to which behavior is delegated to the field class (`*_get_mapping_labels`, active flag labels) versus stored in the field instance.
