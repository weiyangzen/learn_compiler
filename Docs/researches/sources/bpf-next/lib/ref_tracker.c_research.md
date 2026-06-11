# Research: sources/bpf-next/lib/ref_tracker.c

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/ref_tracker.c`
- Purpose: debug-oriented reference tracking facility that records allocation/free stack traces per tracked reference and can report leaks or double-frees.
- Important symbols: `ref_tracker_alloc()`, `ref_tracker_free()`, `ref_tracker_dir_exit()`, `ref_tracker_dir_print[_locked|_snprint]()`, internal `struct ref_tracker`, `struct ref_tracker_dir_stats`, and debugfs helpers when `CONFIG_DEBUG_FS`.
- Dependencies: stack depot/stack trace APIs, list management, refcounts in `ref_tracker_dir`, optional debugfs/xarray/workqueue infrastructure.
- Integration role: subsystems embed/use `ref_tracker_dir` to audit object lifetime discipline and surface outstanding references with stack aggregation.
- Risks: best-effort tracking can degrade to `untracked`/`no_tracker` counters on allocation failure; debugfs teardown is asynchronous and carefully synchronized, so misuse of dir lifetime outside this protocol is dangerous.
- Study notes: freed trackers go to a quarantine list with bounded retention so later double-free reports can show both alloc and free stacks; leak reports aggregate by allocation stack to keep output compact.
