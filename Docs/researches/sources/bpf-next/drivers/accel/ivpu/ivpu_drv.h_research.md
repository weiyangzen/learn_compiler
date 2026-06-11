# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_drv.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_drv.h`
- Purpose: core driver-wide types, constants, debug macros, feature/workaround flags, and helper inlines.
- Important symbols: PCI IDs, hardware generation IDs, SSID/doorbell/cmdq ranges, debug bitmask flags, `struct ivpu_device`, `struct ivpu_file_priv`, `struct ivpu_user_limits`, test mode bits, generation helpers `ivpu_hw_ip_gen()` / `ivpu_hw_btrs_gen()`.
- Dependencies/integration: included nearly everywhere; encodes the object graph linking DRM, MMU, FW, IPC, PM, and hardware subsystems.
- Risks/study notes: generation helpers `dump_stack()` and log on unknown device IDs instead of failing fast. `ivpu_warn_ratelimited` expands to `drm_err_ratelimited`, not `drm_warn_ratelimited`.
