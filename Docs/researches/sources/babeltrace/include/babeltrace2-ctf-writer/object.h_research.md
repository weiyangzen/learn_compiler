# Research: sources/babeltrace/include/babeltrace2-ctf-writer/object.h

Source group: `group-000001-6cdc80a75dca`
Grouped report: `Docs/researches/groups/group-000001-6cdc80a75dca_research.md`

## `sources/babeltrace/include/babeltrace2-ctf-writer/object.h`
Purpose: common reference-count API and safety macros for legacy CTF writer objects. Important symbols: `BT_CTF_OBJECT_PUT_REF_AND_RESET`, `BT_CTF_OBJECT_MOVE_REF`, `bt_ctf_object_get_ref()`, and `bt_ctf_object_put_ref()`, with extensive ownership documentation. Dependencies: none beyond C language support. Integration role: foundational lifetime contract reused by clocks, streams, fields, field types, events, and writers. Risks/study notes: `BT_CTF_OBJECT_MOVE_REF` explicitly warns about self-move when refcount is 1; users of older wrappers ultimately depend on this header’s semantics.
