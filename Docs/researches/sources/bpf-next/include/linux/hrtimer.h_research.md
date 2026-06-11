# Research: sources/bpf-next/include/linux/hrtimer.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hrtimer.h`
- Purpose: primary high-resolution timer API surface and inline helpers for expiration management, starting/canceling/restarting timers, querying remaining time, sleep helpers, and high-res feature gates.
- Important symbols: `enum hrtimer_mode`, `struct hrtimer_sleeper`, expiry setters/getters, `hrtimer_start*`, cancel APIs, remaining-time helpers, `hrtimer_active/is_queued/callback_running/update_function`, forwarding helpers, nanosleep/schedule timeout APIs, CPU hotplug hooks, and `hrtimer_highres_enabled()`.
- Dependencies/integration: builds on the hrtimer type/definition headers, timerqueue, per-cpu tick devices, RT configuration, and timerfd integration.
- Risks: mode bits combine relativity, pinning, soft/hard IRQ execution, and lazy rearm semantics. `hrtimer_update_function()` is only safe for non-enqueued timers, and several behaviors differ materially under `CONFIG_HIGH_RES_TIMERS` and `CONFIG_PREEMPT_RT`.
- Study notes: this header is API-first; pair it with `hrtimer_types.h` and `hrtimer_defs.h` to understand the object model and with `hrtimer_rearm.h` for deferred rearm behavior.
