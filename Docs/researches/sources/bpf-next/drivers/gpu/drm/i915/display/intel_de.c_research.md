# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_de.c

Source group: `group-001651-5d5f7e0a0254`
Grouped report: `Docs/researches/groups/group-001651-5d5f7e0a0254_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_de.c`
- Purpose: MMIO access support for display engine registers, especially polling/wait helpers with DMC wakelock integration.
- Important symbols/configuration: `__intel_de_wait_for_register()` implements exponential-backoff polling until `(reg & mask) == value`; `intel_de_wait_us()/ms()` and the `*_for_set_*` / `*_for_clear_*` wrappers build on it. `intel_de_read8()`/`intel_de_write8()` are restricted to legacy VGA-era cases.
- Dependencies: uses kernel time/delay primitives, DRM warning/logging, and lower-level register accessors declared in `intel_de.h`.
- Integration role: this is the timing/polling backend used throughout DDI code for buffer-idle waits, FEC live-state waits, and other hardware state transitions.
- Risks: timeout choice is semantically important; callers encode hardware assumptions into microsecond/millisecond waits. The fast-then-slow fallback in `intel_de_wait_for_register()` can hide marginal hardware timing until it fails under stress. Atomic vs sleepable behavior is also a correctness boundary.
- Study notes: understand this file before interpreting DDI timeout code. Many higher-level “wait for idle/active/live” helpers are thin policy wrappers around these primitives.
