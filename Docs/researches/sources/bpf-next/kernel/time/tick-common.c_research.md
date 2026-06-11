# Research: sources/bpf-next/kernel/time/tick-common.c

Source group: `group-003939-540ffe92977e`
Grouped report: `Docs/researches/groups/group-003939-540ffe92977e_research.md`

## `sources/bpf-next/kernel/time/tick-common.c`
- Purpose: core tick-device management for periodic mode, device replacement, broadcast interplay, suspend/resume, and timekeeping-CPU ownership.
- Important symbols/config: per-CPU `tick_cpu_device`, `tick_next_period`, `tick_do_timer_cpu`, `tick_periodic()`, `tick_handle_periodic()`, `tick_setup_periodic()`, `tick_setup_device()`, `tick_check_new_device()`, hotplug helpers, `tick_freeze()/tick_unfreeze()` under `CONFIG_SUSPEND`.
- Dependencies: clockevents layer, broadcast helpers from `tick-broadcast.c`, oneshot helpers from `tick-oneshot.c`, jiffies/timekeeping locks, `sched_clock_suspend/resume()`, `hrtimers_resume_local()`.
- Integration role: central coordinator for selecting a local tick device and choosing periodic vs oneshot/broadcast behavior. Also owns handoff of `do_timer()` responsibility across CPUs.
- Risks: incorrect `tick_do_timer_cpu` transitions can stall timekeeping or duplicate updates; device replacement must preserve handler/next-event state; suspend/freeze paths intentionally rely on “no concurrency” assumptions and lockdep annotations.
- Study notes: read before `tick-oneshot.c` and `tick-sched.c`; it sets the overall model for how the kernel chooses and reprograms tick devices.
