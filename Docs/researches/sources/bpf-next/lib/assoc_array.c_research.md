# Research: sources/bpf-next/lib/assoc_array.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/assoc_array.c`
- Purpose: generic associative array core supporting RCU-safe lookup/iteration plus lock-held edit scripting for insert/delete/clear/GC.
- Important symbols: `assoc_array_walk()` navigates nodes/shortcuts using `assoc_array_ops`; `assoc_array_iterate()` / `assoc_array_find()` are read-side entry points; `assoc_array_insert()`, `assoc_array_delete()`, `assoc_array_clear()` build `assoc_array_edit`; `assoc_array_apply_edit()` publishes changes with ordered pointer stores and `call_rcu()`.
- Dependencies/config: heavy use of `assoc_array_priv.h` pointer tagging helpers, `READ_ONCE`, `smp_wmb`, `call_rcu`, slab allocators, and caller-supplied callbacks like `get_key_chunk`, `compare_object`, `diff_objects`, `free_object`.
- Integration role: separates slow structural planning from guaranteed-success publish; supports concurrent readers while writers hold external exclusion until apply/cancel.
- Risks: correctness depends on subtle pointer-tag invariants, parent/back-pointer updates, and barrier ordering; concurrent iteration may duplicate leaves by design; many `BUG_ON()`s indicate corruption is fatal.
- Study notes: the file revolves around three metadata shapes: leaf, node, shortcut. Read `assoc_array_walk()`, then insert/delete builders, then `assoc_array_apply_edit()` to understand the model.
