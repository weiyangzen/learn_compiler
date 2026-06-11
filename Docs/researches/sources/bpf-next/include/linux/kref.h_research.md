# Research: sources/bpf-next/include/linux/kref.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kref.h`
- Purpose: small generic reference-counting helper built on `refcount_t`.
- Important symbols/config: `struct kref`, `KREF_INIT`, `kref_init()`, `kref_get()`, `kref_put()`, `kref_put_mutex()`, `kref_put_lock()`, and `kref_get_unless_zero()`.
- Integration role: embedded in generic kernel objects that want standard refcount semantics without depending on the full kobject stack.
- Risks/study notes: `kref_put()` requires a non-NULL, non-`kfree()` release callback. `kref_get_unless_zero()` is the key helper for lookup/remove races and is explicitly motivated by lookup-structure lifetime problems.
