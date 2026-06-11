# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_jiffies.h

Source group: `group-001653-4f6df4e31c63`
Grouped report: `Docs/researches/groups/group-001653-4f6df4e31c63_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_jiffies.h`
- Purpose: tiny timing helpers for jiffies-based timeout calculation and “wait remaining time since event A” semantics.
- Important symbols/configuration: `msecs_to_jiffies_timeout()` adds one jiffy and caps at `MAX_JIFFY_OFFSET`; `wait_remaining_ms_from_jiffies()` computes a target time once and sleeps uninterruptibly until reached.
- Dependencies: `linux/jiffies.h`, `schedule_timeout_uninterruptible()`, `time_after()`.
- Integration role: shared utility for display code that needs minimum-delay sequencing based on a previously recorded jiffies timestamp.
- Risks: uses uninterruptible sleep; callers must ensure that is acceptable. The helper assumes timestamp and wait duration are sensible and uses current `jiffies` only once to avoid drift.
- Study notes: the added `+1` jiffy is deliberate to avoid undershooting the requested timeout after conversion truncation.
