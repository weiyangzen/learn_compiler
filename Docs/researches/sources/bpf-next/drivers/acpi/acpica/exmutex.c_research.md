# Research: sources/bpf-next/drivers/acpi/acpica/exmutex.c

Source group: `group-001023-765ece4f95e4`
Grouped report: `Docs/researches/groups/group-001023-765ece4f95e4_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exmutex.c`
- Purpose: AML mutex acquire/release implementation, including recursion depth, sync-level enforcement, per-thread acquired-mutex tracking, and global-lock special handling.
- Important symbols: `acpi_ex_acquire_mutex_object()` is the low-level acquire path with recursive-acquire support and a special branch for `acpi_gbl_global_lock_mutex`; `acpi_ex_acquire_mutex()` enforces AML sync-level ordering and links first-time acquisitions into the thread list; `acpi_ex_release_mutex_object()` decrements depth and releases OS/global lock on final release; `acpi_ex_release_mutex()` verifies ownership and sync-level correctness before restoring previous sync level; `acpi_ex_release_all_mutexes()` force-releases all thread-owned mutexes on interpreter thread exit.
- Dependencies: thread state structures, OS mutex APIs, global-lock event helpers from `acevents`.
- Integration role: concurrency-control core for AML `Acquire`/`Release` and for field/global-lock interactions.
- Risks: sync-level bookkeeping is subtle, especially when multiple mutexes share a level and are released out of order; global lock is intentionally releasable outside strict owner-thread matching; force-release path assumes interpreter-thread teardown semantics.
- Study notes: the `original_sync_level` migration in `acpi_ex_unlink_mutex()` is the key detail preserving correct sync-level restoration.
