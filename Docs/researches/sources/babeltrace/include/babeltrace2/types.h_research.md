# Research: sources/babeltrace/include/babeltrace2/types.h

Source group: `group-000006-fadfb45de6bf`
Grouped report: `Docs/researches/groups/group-000006-fadfb45de6bf_research.md`

## `sources/babeltrace/include/babeltrace2/types.h`
- Purpose: Central forward-declaration and common-type header shared by the public API.
- Important symbols/configuration: Opaque typedefs for nearly all public object types; `bt_bool` with `BT_TRUE`/`BT_FALSE`; `bt_listener_id`; `bt_uuid` as `const uint8_t *`; `bt_property_availability`; `bt_message_array_const`.
- Dependencies: Includes `<stdint.h>` only; guarded to require inclusion through `babeltrace.h`.
- Integration role: Minimizes header coupling and stabilizes ABI by exposing opaque pointers instead of struct layouts.
- Risks: `bt_bool` is an `int`, not C99 `bool`, explicitly for ABI reasons. `bt_uuid` is pointer-based, so ownership/lifetime come from the producing object, not the type itself. There is a duplicated `typedef struct bt_message_iterator bt_message_iterator;`, harmless in C but a sign to watch generator/manual header hygiene.
- Study notes: This file explains the ABI strategy of the library better than most others: forward declarations plus simple scalar typedefs keep the surface C-compatible and binary-stable.
