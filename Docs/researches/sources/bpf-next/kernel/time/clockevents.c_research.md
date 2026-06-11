# Research: sources/bpf-next/kernel/time/clockevents.c

Source group: `group-003938-a1211d7015fb`
Grouped report: `Docs/researches/groups/group-003938-a1211d7015fb_research.md`

## `sources/bpf-next/kernel/time/clockevents.c`
- Purpose: manages registration, state transitions, programming, replacement, unbinding, suspend/resume, and sysfs exposure of clock event devices.
- Important symbols/config:
  - Global lists: `clockevent_devices`, `clockevents_released`; protected by `clockevents_lock` and `clockevents_mutex`.
  - Exported API: `clockevent_delta2ns()`, `clockevents_unbind_device()`, `clockevents_register_device()`, `clockevents_config_and_register()`.
  - State machine helpers: `__clockevents_switch_state()`, `clockevents_switch_state()`, `clockevents_shutdown()`, `clockevents_program_event()`.
  - `CONFIG_GENERIC_CLOCKEVENTS_MIN_ADJUST`: adaptive growth of `min_delta_ns` after repeated programming failures.
  - `CONFIG_GENERIC_CLOCKEVENTS_COUPLED`: optional clocksource-coupled programming path via `ktime_expiry_to_cycles()` and `set_next_coupled`.
  - `CONFIG_SYSFS`: per-CPU and broadcast sysfs devices exposing current and unbindable clockevent devices.
- Dependencies/integration:
  - Tightly coupled to tick code via `tick_check_new_device()`, `tick_install_replacement()`, `tick_broadcast_*()`, `tick_shutdown()`, and `per_cpu(tick_cpu_device, cpu)`.
  - Device registration expects drivers to provide `set_next_event`, state callbacks, masks, and frequency/min/max tick data.
- Risks/study notes:
  - `clockevents_program_event()` is the core timing path: converts absolute `ktime_t` to device cycles, clamps against min/max delta, and can force a minimum-delay programming fallback.
  - Unbind flow is SMP-sensitive: remote CPU callback may replace an in-use per-CPU device before removal.
  - Frequency updates must run on the owning CPU for per-CPU devices; broadcast devices are handled specially.
