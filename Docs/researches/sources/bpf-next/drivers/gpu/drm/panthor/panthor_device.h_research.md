# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_device.h

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_device.h`
- Purpose: shared core types, inline helpers, and IRQ-generation macros for the driver.
- Important symbols: `struct panthor_device` aggregates DRM base device plus clocks, hardware blocks, reset/PM/unplug state, profiling mask, and optional debugfs GEM tracking; `struct panthor_file` stores per-open VM/group pools and stats; `panthor_device_resume_and_get()` wraps runtime PM recovery; `PANTHOR_IRQ_HANDLER()` auto-generates raw/threaded IRQ handlers, suspend/resume helpers, and event-mask update helpers.
- Dependencies/integration: included broadly across Panthor; provides the common MMIO accessors (`gpu_read/write*`) and polling macros used everywhere.
- Risks/study notes: the IRQ macro encodes substantial concurrency behavior and assumes hardware-specific handler functions only process status bits already masked/latched; PM recovery uses `recovery_needed` atomics to force RPM back to suspended after resume failure.
