# Research: sources/babeltrace/src/ctf-writer/object.h

Source group: `group-000021-ab72fe085771`
Grouped report: `Docs/researches/groups/group-000021-ab72fe085771_research.md`

## `sources/babeltrace/src/ctf-writer/object.h`
- Purpose: core ownership/refcount framework for the writer subsystem, including optional parent/child lifetime coupling.
- Important symbols: `struct bt_ctf_object`; init variants (`init`, `init_shared`, `init_unique`, `init_shared_with_parent`); parent APIs (`set_parent`, `borrow_parent`, `get_parent`); refcount ops (`get_no_null_check`, `put_no_null_check`); `bt_ctf_object_with_parent_release_func()`.
- Dependencies and role: foundational header used by nearly every object type in this subset.
- Risks/study notes: parented shared objects can hit `ref_count == 0` while still reachable through a parent, and `bt_ctf_object_get_no_null_check()` contains explicit parent resurrection logic for that case. `spec_release_func` and `parent_is_owner_listener_func` make destruction order subtle; misuse can create hard-to-trace lifetime bugs.
