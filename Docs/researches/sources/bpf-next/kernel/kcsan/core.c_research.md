# Research: sources/bpf-next/kernel/kcsan/core.c

Source group: `group-003917-7801e779d009`
Grouped report: `Docs/researches/groups/group-003917-7801e779d009_research.md`

## `sources/bpf-next/kernel/kcsan/core.c`
- Purpose: main KCSAN runtime implementing watchpoint setup/consumption, access classification, TSAN ABI entrypoints, weak-memory modeling, scoped accesses, atomic handling, and remote reporting hooks.
- Important symbols/configuration: global knobs `kcsan_early_enable`, delay and skip parameters, `kcsan_enabled`; watchpoint storage `watchpoints[]`; fast-path helpers `find_watchpoint()`, `should_watch()`, `check_access()`; slow paths `kcsan_found_watchpoint()` and `kcsan_setup_watchpoint()`; context management `get_ctx()`, scoped/reorder helpers; exported control APIs such as `kcsan_disable_current()`, `kcsan_nestable_atomic_begin()`, `kcsan_begin_scoped_access()`. Huge TSAN ABI surface is provided by `__tsan_*` functions and memory-barrier shims.
- Dependencies: `encoding.h`, `kcsan.h`, `permissive.h`, per-task/per-CPU `kcsan_ctx`, report functions in `report.c`, compiler-emitted TSAN calls, IRQ and scheduler state.
- Integration role: this is the executable heart of KCSAN; instrumented kernel code calls into this file for every relevant load/store/barrier/atomic builtin.
- Risks: extremely concurrency-sensitive. Shared task/interrupt context, watchpoint encoding collisions, deliberate delays, scoped-access state, and reorder modeling all trade precision for low overhead. Many safety properties depend on “fast path does almost nothing” and on build flags that keep KCSAN itself uninstrumented.
- Study notes: read in layers: fast-path access triage, watchpoint encoding, slow-path reporting, then TSAN ABI wrappers. Weak-memory support is mostly expressed through `reorder_access` plus barrier instrumentation, not full memory-model simulation.
