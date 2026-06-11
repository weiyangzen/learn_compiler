# Research: sources/bpf-next/kernel/smpboot.h

Source group: `group-003937-694e773e6866`
Grouped report: `Docs/researches/groups/group-003937-694e773e6866_research.md`

## `sources/bpf-next/kernel/smpboot.h`
- Purpose: local kernel header for SMP boot/thread helpers.
- Important symbols: idle-thread helpers gated by `CONFIG_GENERIC_SMP_IDLE_THREAD`; thread lifecycle helpers `smpboot_create_threads()`, `smpboot_park_threads()`, `smpboot_unpark_threads()`; `cpuhp_threads_init()`.
- Dependencies/config: exports stub inlines when generic idle threads are disabled, so callers can compile without extra `#ifdef`s.
- Integration role: thin internal interface between generic hotplug code and subsystems that need per-CPU threads or boot idle-thread setup.
- Risks: `idle_thread_get()` returns `NULL` in the stubbed case but `ERR_PTR(-ENOMEM)` in the real implementation, so callers need to know which contract they are using.
- Study notes: pair this with `smpboot.c`; the header is intentionally small and mostly hides config conditionals.
