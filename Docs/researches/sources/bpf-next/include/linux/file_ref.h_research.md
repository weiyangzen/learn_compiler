# Research: sources/bpf-next/include/linux/file_ref.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/file_ref.h`
- Purpose: specialized file reference-count implementation designed for file objects, including SLAB_TYPESAFE_BY_RCU reuse behavior.
- Important symbols: sentinel ranges `FILE_REF_*`, `file_ref_t`, `file_ref_init()`, `file_ref_get()`, `file_ref_inc()`, `file_ref_put()`, `file_ref_put_close()`, `file_ref_read()`.
- Dependencies/integration: uses `atomic_long` semantics and explicit preemption control; intended to replace generic refcount patterns for `struct file`.
- Risks/study notes: the counter stores `count - 1`, so zero raw value means one live ref. Dead/saturation zones are deliberate to tolerate races and recycled objects. `file_ref_put()` disables preemption around the decrement path to avoid slab-page UAF during RCU-safe reuse.
