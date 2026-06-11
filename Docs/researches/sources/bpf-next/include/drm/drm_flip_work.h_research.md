# Research: sources/bpf-next/include/drm/drm_flip_work.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_flip_work.h`
Defines a small post-flip deferred-work queue abstraction: callback type `drm_flip_func_t`, state object `drm_flip_work`, and queue/commit/init/cleanup APIs. It depends on workqueues, spinlocks, and list management, and is intended for cleanup or unref tasks that must happen after flip/vblank from workqueue context. The key semantic note is that `drm_flip_work_commit()` is atomic-context safe while actual work runs later. Study risk: the struct field is spelled `commited`, reflecting internal queue naming rather than public ABI, but callers still must understand queued-vs-committed lifetime.
