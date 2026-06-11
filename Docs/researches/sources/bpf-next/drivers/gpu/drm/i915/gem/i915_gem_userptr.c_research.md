# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_userptr.c

Source group: `group-001673-a5e71f4b8a5f`
Grouped report: `Docs/researches/groups/group-001673-a5e71f4b8a5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_userptr.c`
Implements userptr GEM objects backed by user pages with MMU interval notifier tracking. With `CONFIG_MMU_NOTIFIER`, it sets up an `mmu_interval_notifier`, pins user pages on submit (`i915_gem_object_userptr_submit_init()`), builds an SG table in `i915_gem_userptr_get_pages()`, unbinds/releases pages on invalidation-sensitive paths, and blocks export/pread/pwrite for this object type. Dependencies include GUP, MMU notifier APIs, SG/GTT remapping, object locks, and ioctl handle creation; integration role is mapping user virtual memory into GEM with retry-on-invalidation semantics. Risks are high: notifier/GUP race handling relies on sequence numbers and `-EAGAIN`, dirtying in `put_pages()` uses `trylock_page()` and may miss some dirtying under migration, and the uAPI intentionally forbids several operations to avoid unsafe semantics.
