# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_device.c

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_device.c`
- Purpose: central device lifecycle and PM coordinator for Panthor.
- Important symbols: `panthor_device_init()` sequences SoC data lookup, mutex/completion setup, dummy flush page allocation, reset workqueue, clocks/power domains/devfreq, MMIO mapping, runtime PM, then HW/power/GPU/coherency/MMU/FW/scheduler init and DRM registration; `panthor_device_unplug()` serializes one-time unplug and cascades subsystem shutdown; `panthor_device_resume()` / `panthor_device_suspend()` coordinate clocks, devfreq, MMIO-user mappings, reset recovery, and per-block suspend/resume.
- Dependencies/integration: integrates nearly every Panthor subsystem plus runtime PM and DRM anon-inode VM mappings for userspace MMIO pages.
- Risks/study notes: reset/unplug paths are concurrency-heavy and rely on `drm_dev_enter()` plus `unplug.done`; MMIO mapping correctness depends on `pm.mmio_lock` and `unmap_mapping_range()` around PM state transitions; `panthor_exception_name()` maps sparse exception codes via array-designated initializers, so unknown codes intentionally collapse to a generic string.
