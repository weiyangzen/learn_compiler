# Research: sources/binutils-gdb/gold/gold.cc

Source group: `group-000433-f77ceb51cc3d`
Grouped report: `Docs/researches/groups/group-000433-f77ceb51cc3d_research.md`

## `sources/binutils-gdb/gold/gold.cc`
- Purpose: top-level linker orchestration. Handles exit paths, OOM/unreachable helpers, and most importantly the scheduling of initial, middle, GC-specific, and final workqueue tasks.
- Important symbols/configuration: `gold_exit`, `gold_nomem`, `do_gold_unreachable`, helper runners `Middle_runner` and `Gc_runner`, `queue_initial_tasks`, `queue_middle_gc_tasks`, `queue_middle_tasks`, `queue_final_tasks`, `process_incremental_input`.
- Dependencies: nearly every major subsystem: options, target selection, workqueue/tasks, directory search, symbol reading, layout, reloc handling, plugins, GC, ICF, incremental linking, timers.
- Integration role: this is the execution plan for gold. It determines task ordering, blocker/token dependencies, incremental-link behavior, plugin hooks, GC/ICF preprocessing, section layout, relocation scanning, output writing, and final close/build-id steps.
- Risks: very high coordination complexity. Correctness depends on blocker counts matching queued tasks, especially across GC/ICF and postprocessing branches. Incremental paths synthesize or reuse objects based on change detection; bugs here can preserve stale layout/state. Many fatal configuration incompatibilities are enforced here (`-r` with GC/ICF, `-static` with dynobjs, non-ELF dynamic outputs, split-stack mixing).
- Study notes: task scheduling is phase-based rather than fully free-form; GC moves relocation reading earlier so live-section closure can happen before final layout, while ICF runs after GC to avoid folding dead sections.
