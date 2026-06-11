# Research: sources/bpf-next/drivers/gpu/drm/tyr/driver.rs

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/tyr/driver.rs`
- Purpose: main Rust platform/DRM driver implementation for Tyr.
- Key symbols: `TyrPlatformDriverData`, `TyrDrmDeviceData`, `TyrDrmDriver`, `issue_soft_reset`, `INFO`, `platform::Driver::probe`, `drm::Driver` ioctl declaration.
- Dependencies/integration: acquires clocks/regulators/MMIO, performs reset and L2 power-on via `regs`/`gpu`, builds `GpuInfo`, registers a DRM device, and exposes `PANTHOR_DEV_QUERY` for compatibility.
- Risks: probe enables clocks before many fallible steps and relies on drop for disable; `INFO.name = "panthor"` intentionally aliases userspace ABI; current implementation exposes very little beyond query support.
