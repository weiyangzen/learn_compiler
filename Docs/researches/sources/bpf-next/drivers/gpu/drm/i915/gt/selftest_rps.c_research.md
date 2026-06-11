# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_rps.c

Source group: `group-001681-3cbfbf10d7e7`
Grouped report: `Docs/researches/groups/group-001681-3cbfbf10d7e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_rps.c`
- Purpose: comprehensive RPS selftests covering clock interval calibration, direct frequency control, measured workload scaling, interrupt delivery, power savings, and dynamic reclocking.
- Important symbols/configuration: `create_spin_counter()` builds a self-looping batch that increments CS GPRs and optionally stores them to memory; `rps_set_check()` forces a requested frequency and waits for the actual frequency to settle. `live_rps_clock_interval()`, `live_rps_control()`, `live_rps_frequency_cs()`, `live_rps_frequency_srm()`, `live_rps_interrupt()`, `live_rps_power()`, and `live_rps_dynamic()` each target a distinct RPS mechanism. `CPU_LATENCY` optionally suppresses CPU C-state noise with PM QoS.
- Dependencies: RPS/PM/RC6 internals, spinners, engine heartbeat suppression, forcewake/MMIO access, RAPL, sorting/median-like filtering, and GT clock conversion helpers.
- Integration role: validates the full stack from “can software request a freq?” to “does hardware generate up/down events?” to “does workload rate and power actually track requested frequency?”.
- Risks: many assertions are measurement-based and sensitive to throttling, firmware behavior, and platform noise; the code already tolerates some cases with warnings, skips, or `-EINTR` non-fatal diagnostics. It also overrides `rps->work.func` with `dummy_rps_work()` to isolate tests from normal policy work.
- Study notes: there are two measurement styles worth separating: CS-register sampling (`frequency_cs`) and SRM-to-memory sampling (`frequency_srm`). Both compare observed progress against actual RPS frequencies rather than just requested limits.
