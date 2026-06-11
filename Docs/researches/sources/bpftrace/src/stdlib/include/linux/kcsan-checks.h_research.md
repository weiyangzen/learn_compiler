# Research: sources/bpftrace/src/stdlib/include/linux/kcsan-checks.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/kcsan-checks.h`
- Purpose: KCSAN runtime API and macro layer for explicit race checks, barrier instrumentation, scoped assertions, and temporary suppression/atomic regions.
- Important symbols: access-type flags (`KCSAN_ACCESS_*`), runtime hooks like `__kcsan_check_access`, barrier hooks/macros (`kcsan_mb`, `kcsan_wmb`, etc.), enable/disable and atomic-region functions, `struct kcsan_scoped_access`, scoped cleanup macro, explicit check macros (`kcsan_check_read/write`), and assertion helpers (`ASSERT_EXCLUSIVE_WRITER`, `ASSERT_EXCLUSIVE_ACCESS`, `ASSERT_EXCLUSIVE_BITS`).
- Dependencies: `linux/compiler_attributes.h`, `linux/types.h`; barrier macros assume `barrier()` exists from compiler headers.
- Integration role: concurrency-debugging contract layered over compiler instrumentation and optional runtime support.
- Risks/study notes: behavior changes across `CONFIG_KCSAN`, `__SANITIZE_THREAD__`, `CONFIG_KCSAN_WEAK_MEMORY`, and `CONFIG_KCSAN_IGNORE_ATOMICS`; many macros become no-ops, so testing configuration matters.
