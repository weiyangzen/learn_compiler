# Research: sources/bpf-next/drivers/md/dm-builtin.c

Source group: `group-002076-c6c69b3946d0`
Grouped report: `Docs/researches/groups/group-002076-c6c69b3946d0_research.md`

## `sources/bpf-next/drivers/md/dm-builtin.c`
- Purpose: provides a built-in `dm_kobject_release()` so kobject release code does not live in an unloadable module.
- Important symbols/configuration: single exported symbol `dm_kobject_release(struct kobject *kobj)`; it calls `complete(dm_get_completion_from_kobject(kobj))`.
- Dependencies: `dm-core.h` for `dm_get_completion_from_kobject()`, kernel kobject/completion semantics.
- Integration role: solves a DM sysfs/module-lifetime race documented in the file comment. The release callback must remain built into the kernel so a delayed final `kobject_put()` cannot execute code from an unloaded module.
- Risks: almost all correctness is in the placement/lifetime guarantee, not the body. Moving this callback back into a module would reintroduce the unload race.
- Study notes: the long comment is the key artifact here; the implementation is intentionally tiny because the lifetime boundary is the real feature.
