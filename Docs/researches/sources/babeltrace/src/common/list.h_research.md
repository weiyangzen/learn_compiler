# Research: sources/babeltrace/src/common/list.h

Source group: `group-000011-149f36b0923d`
Grouped report: `Docs/researches/groups/group-000011-149f36b0923d_research.md`

## `sources/babeltrace/src/common/list.h`
- Purpose: intrusive doubly linked list API patterned after Linux/glibc list helpers.
- Important symbols/configuration: `struct bt_list_head`, `BT_LIST_HEAD`, `BT_INIT_LIST_HEAD`, add/delete/move/replace/splice functions, `bt_list_entry`, and iteration macros including safe reverse/entry iteration.
- Dependencies/integration: standalone C utility; intended for internal container structs embedding `bt_list_head`.
- Risks: intrusive lists require correct embedding and lifetime management; `bt_list_del()` does not reinitialize removed nodes; macro iteration relies on GNU `__typeof__`; `bt_list_replace_init()` logic is subtle and worth validating before reuse.
- Study notes: deprecated for new C++ code, but still relevant for low-level C subsystems.
