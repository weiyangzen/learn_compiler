# Research: sources/binutils-gdb/gdbsupport/refcounted-object.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/refcounted-object.h`
Purpose: intrusive refcount base class plus policies for `gdb::ref_ptr`.

Key symbols: `refcounted_object` with `incref`, `decref`, `refcount`; policy structs `refcounted_object_ref_policy` and `refcounted_object_delete_ref_policy<T>`.

Dependencies/integration: intended for use with an external smart pointer type that calls these policy hooks.

Risks/study notes: refcount is plain `int`, not atomic; thread safety must be external. Delete policy assumes object lifetime should end exactly at zero.
