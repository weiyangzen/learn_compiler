# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_slpc.c

Source group: `group-001681-3cbfbf10d7e7`
Grouped report: `Docs/researches/groups/group-001681-3cbfbf10d7e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_slpc.c`
- Purpose: validates GuC SLPC frequency control, max/min clamping, power behavior, and cross-tile interaction under load.
- Important symbols/configuration: `slpc_set_min_freq()`, `slpc_set_max_freq()`, `slpc_set_freq()`, and `slpc_restore_freq()` wrap GuC SLPC commands and enforce a host-to-GuC settling delay (`H2G_DELAY`). `vary_min_freq()`, `vary_max_freq()`, `max_granted_freq()`, and `slpc_power()` are the core checks. `run_test()` spins workloads per engine and dispatches by `enum test_type`. `live_slpc_tile_interaction()` runs one worker per GT in parallel.
- Dependencies: GuC SLPC APIs, RPS actual/requested frequency reads, spinner workloads, GT perf-limit-reasons MMIO, RAPL power measurement, engine heartbeat suppression, and multi-GT iteration.
- Integration role: this is the SLPC analogue of the RPS tests, but specifically for GuC-managed frequency policy and its behavior across multiple GTs/tiles.
- Risks: frequency validation is delayed and approximate because control is asynchronous; the code explicitly sleeps after H2G requests. Media engines are skipped for some RP0 checks because their max differs from the primary GT. Power tests inherit the same measurement noise caveats as RPS.
- Study notes: unlike `selftest_rps.c`, this file validates the GuC-facing software control plane, including restoring `ignore_eff_freq` and original min/max bounds after each run.
