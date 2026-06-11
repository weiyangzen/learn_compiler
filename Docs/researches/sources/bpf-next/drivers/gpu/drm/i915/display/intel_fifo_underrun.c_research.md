# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_fifo_underrun.c

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fifo_underrun.c`
Central FIFO-underrun reporting/clearing logic for CPU pipes and PCH transcoders, including debug register decoding and FBC escalation. Important symbols: platform-specific enable/disable/check helpers, `intel_cpu_fifo_underrun_irq_handler()`, `intel_pch_fifo_underrun_irq_handler()`, `intel_check_*_fifo_underruns()`, and `read_underrun_dbg_info()` which also calls `intel_fbc_read_underrun_dbg_info()`. Dependencies/integration: uses IRQ locking, display IRQ programming, per-CRTC disable flags, tracepoints, and FBC’s “disable on underrun” path; risks are shared interrupt domains that effectively gate all pipes together and stale debug bits that must be cleared before re-enabling reporting.
