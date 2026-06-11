# Research: sources/bpf-next/lib/debugobjects.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/debugobjects.c`
- Purpose: generic lifetime/state-machine debugger for kernel objects, with tracking, fixups, pool management, debugfs stats, and optional selftest.
- Important symbols: hash table `obj_hash`, pools `pool_global`, `pool_to_free`, per-CPU `pool_pcpu`; core APIs `debug_object_init/activate/deactivate/destroy/free/assert_init/active_state`; alloc/free helpers; selftest descriptor and fixups under `CONFIG_DEBUG_OBJECTS_SELFTEST`.
- Dependencies/configuration: uses raw spinlocks, per-CPU state, workqueues, static keys, kmem caches, debugfs, CPU hotplug, early params (`debug_objects`, `no_debug_objects`), and multiple config guards (`DEBUG_OBJECTS_FREE`, `DEBUG_FS`, `HOTPLUG_CPU`, `PREEMPT_RT`).
- Integration role: hashed `struct debug_obj` records track object address, descriptor, primary state, and active substate; fast path uses per-CPU batch pools once `obj_cache_enabled` is on, with delayed work draining excess objects back to the slab cache.
- Risks/study notes: concurrency model is subtle: hash buckets are locked individually, pools mix per-CPU lockless assumptions with guarded batch movement, and OOM disables the subsystem globally; visible fixup hooks are the escape hatch for object-specific recovery logic.
