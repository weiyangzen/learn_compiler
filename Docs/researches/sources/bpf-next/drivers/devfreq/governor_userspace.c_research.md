# Research: sources/bpf-next/drivers/devfreq/governor_userspace.c

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/governor_userspace.c`
- Userspace governor: stores a user-requested frequency in `governor_data` and applies it through `update_devfreq()` when `set_freq` sysfs is written.
- Important symbols: `struct userspace_data { user_frequency, valid }`; `userspace_init()` allocates state and creates a governor-specific sysfs group named `userspace/set_freq`; `devfreq_userspace_func()` falls back to `previous_freq` until a user value is marked valid.
- Integration/risk notes: locking is local to `devfreq->lock`; sysfs teardown handles the post-`device_del()` case by checking `kobj.sd`; no validation beyond numeric parsing is done here, so the core target path and OPP layer enforce actual bounds.
