# Research: sources/bpf-next/kernel/scftorture.c

Source group: `group-003931-4d93e9280370`
Grouped report: `Docs/researches/groups/group-003931-4d93e9280370_research.md`

## `sources/bpf-next/kernel/scftorture.c`
- Purpose: torture module for `smp_call_function()` variants and `resched_cpu()`, intended to stress IPI-based cross-CPU callbacks under varied wait/no-wait patterns and optional CPU hotplug/stutter/shutdown scenarios.
- Important symbols: `scf_selector` and `scf_sel_*()` build weighted random primitive selection; `scftorture_invoke_one()` issues the actual calls; `scf_handler()`/`scf_handler_1()` validate callback execution and simulate latency; `scf_torture_stats_print()` aggregates results and error counters.
- Configuration and dependencies: driven by many `torture_param()` module parameters for weights, thread count, holdoff, hotplug cadence, and verbosity. Uses the torture framework, per-CPU free lists, completions for RPC-style tests, and optional built-in-only `resched_cpu()`.
- Integration role: this is test infrastructure, not production scheduler logic. It exercises memory-ordering assumptions (`scfc_in`/`scfc_out`), offline-CPU handling, and async completion behavior around the smp-call-family APIs.
- Risks and study notes: some paths intentionally leak on detected ordering failures to preserve evidence; allocation failures change behavior and add sleeps; affinity/offline races are handled but are central to understanding the stress model.
