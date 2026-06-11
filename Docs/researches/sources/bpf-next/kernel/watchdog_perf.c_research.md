# Research: sources/bpf-next/kernel/watchdog_perf.c

Source group: `group-003954-b6ff2d998d83`
Grouped report: `Docs/researches/groups/group-003954-b6ff2d998d83_research.md`

## `sources/bpf-next/kernel/watchdog_perf.c`
- Purpose: perf/NMI-based hardlockup backend. It programs a per-CPU pinned perf event, uses overflow callbacks as NMI-like watchdog interrupts, and reports hard lockups through the generic watchdog layer.
- Important symbols/configuration:
  - `DEFINE_PER_CPU(struct perf_event *, watchdog_ev)` stores each CPU’s active event.
  - `wd_hw_attr` and `fallback_wd_hw_attr` define the perf event template; default source is `PERF_COUNT_HW_CPU_CYCLES`, overridable to raw events via `hardlockup_config_perf_event()`.
  - `watchdog_overflow_callback()` clears throttling state, ignores active panics, optionally timestamp-filters the sample, then calls `watchdog_hardlockup_check()`.
  - `hardlockup_detector_event_create()` sets `sample_period = hw_nmi_get_sample_period(watchdog_thresh)` and tries primary then fallback attrs.
  - `watchdog_hardlockup_enable()` creates the event, logs first global enable, initializes timestamp state, and enables the event.
  - `watchdog_hardlockup_disable()` disables and releases the event.
  - `hardlockup_detector_perf_adjust_period()` updates an active event period when CPU frequency assumptions change.
  - `hardlockup_detector_perf_stop()` / `restart()` globally suspend/resume active events, intended for x86 perf HT issues.
  - `watchdog_hardlockup_probe()` validates arch availability, sample-period calculation, and PMU support with a temporary event.
  - Optional `CONFIG_HARDLOCKUP_CHECK_TIMESTAMP` adds `last_timestamp`, `nmi_rearmed`, and `watchdog_hrtimer_sample_threshold`; `watchdog_update_hrtimer_threshold()` makes the NMI path tolerant of turbo/frequency-induced timing mismatches.
- Dependencies/integration role:
  - Depends on the perf subsystem, PMU event creation, NMI context constraints, panic handling, and generic watchdog callbacks from `watchdog.c`.
  - This is the classic hardware-counter-backed hardlockup detector implementation used when the platform supports reliable perf NMI events.
- Risks:
  - Hardware/arch sensitivity is explicit: PMU support, raw event configuration, HT bugs, and timestamp filtering all exist because the backend is platform-fragile.
  - False positives are possible when NMI cadence outruns the hrtimer cadence; the timestamp filter is the visible mitigation.
  - The backend permanently consumes a hardware PMU counter while enabled.
- Study notes:
  - The probe/create/enable path is the core flow to trace.
  - Compare this file with `watchdog_buddy.c`: both satisfy the same generic API but differ completely in sensing mechanism and false-positive controls.
