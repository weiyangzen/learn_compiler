# Research: sources/bpf-next/include/linux/ref_tracker.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/ref_tracker.h`
Purpose: optional debug facility for tracking reference acquisition/release provenance and quarantining dead trackers. `struct ref_tracker_dir` is conditionally populated only under `CONFIG_REF_TRACKER`.

Important symbols/config: live state includes lock, active/quarantine lists, `untracked`/`no_tracker` counters, class name, and `quarantine_avail`. `ref_tracker_dir_init()` initializes debugfs exposure and calls `stack_depot_init()` for stack recording.

Dependencies/integration: depends on refcounting, spinlocks, list management, and stack depot; debugfs helpers become no-ops without `CONFIG_DEBUG_FS`. Under `!CONFIG_REF_TRACKER`, all APIs collapse to inert inline stubs returning success/zero.

Risks/study notes: because the entire struct layout changes with config, code must not access fields outside the guarded APIs. The quarantine concept suggests use-after-free/leak diagnostics rather than runtime ownership enforcement.
