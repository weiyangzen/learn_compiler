# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_flipq.c

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_flipq.c`
Implements Pipe DMC flip queues for timed DSB execution on newer platforms. Important symbols: queue sizing/offset helpers, per-CRTC init, support gating in `intel_flipq_supported()`, execution-time estimation, preemption, queue-tail writes, enable/disable/reset, `intel_flipq_add()`, and distinct entry layouts for LNL vs PTL. Dependencies/integration: requires loaded DMC firmware, pipe DMC MMIO, DSBs, vblank/VRR timing, and several display WAs; risks are queue overflow, preempt timeouts, firmware/platform version coupling, and assumptions about event triggering/scanline timing.
