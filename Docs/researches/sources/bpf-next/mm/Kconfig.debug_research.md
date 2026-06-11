# Research: sources/bpf-next/mm/Kconfig.debug

Source group: `group-003994-ec6b14c4742b`
Grouped report: `Docs/researches/groups/group-003994-ec6b14c4742b_research.md`

## `sources/bpf-next/mm/Kconfig.debug`
- Purpose: debug-focused MM configuration menu.
- Important configuration: `PAGE_EXTENSION`, `DEBUG_PAGEALLOC`, `SLUB_DEBUG`, `PAGE_OWNER`, `PAGE_TABLE_CHECK`, `PAGE_POISONING`, `DEBUG_PAGE_REF`, `DEBUG_KMEMLEAK`, and `PER_VMA_LOCK_STATS`. Several select shared MM infrastructure such as `PAGE_EXTENSION`, `STACKDEPOT`, `DEBUG_FS`, and `STACKTRACE`.
- Dependencies: tied to `DEBUG_KERNEL`, architecture capabilities, `MMU`, `SYSFS`, and sanitizer/debug subsystems.
- Integration role: toggles instrumentation and validation around allocator/page metadata behavior, which affects files listed in `mm/Makefile` and the runtime/debug surfaces around MM state.
- Risks: some options materially change runtime behavior or memory layout, not just diagnostics. `PAGE_EXTENSION` is especially important because other features depend on extra per-page storage.
- Study notes: cross-check this file with `mm/Makefile` because many of these configs directly add debug object files or disable sanitizers/coverage for them.
