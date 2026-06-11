# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_device.c

Source group: `group-001832-e868ca13ed30`
Grouped report: `Docs/researches/groups/group-001832-e868ca13ed30_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_device.c`
- Purpose: top-level Xe DRM device/file lifecycle implementation: file open/close, ioctls, mmap, device creation, multi-stage probe, remove/shutdown, wedge handling, PM-sensitive flush helpers, and ASID-to-VM lookup.
- Important symbols/configuration: `xe_file_open()/close()`, `xe_ioctls[]`, `xe_driver_fops`, `xe_device_create()`, `xe_device_probe_early()`, `xe_device_probe()`, `xe_device_remove()`, `xe_device_shutdown()`, driver-FLR helpers, wedging APIs (`xe_device_declare_wedged()`, `xe_device_validate_wedged_mode()`), cache flush helpers (`xe_device_wmb()`, `xe_device_l2_flush()`, `xe_device_td_flush()`), `xe_device_asid_to_vm()`.
- Dependencies: nearly every major Xe subsystem: BO/TTM, VM, GGTT, GT/tile init, MMIO, IRQ, PM, display, OA, PXP, PSMI, SR-IOV, config defaults, devcoredump, debugfs, sysfs, hwmon, I2C, shrinkers, pagefault, VSEC, late bind, etc.
- Integration role: this is the device orchestration hub. It wires DRM file ops and ioctls to Xe internals, sequences probe in dependency order, registers debug/sysfs/user interfaces, and enforces global failure policy through wedging and shutdown/remove flows.
- Risks: probe is highly ordered and failure-unwind relies on drmm/devm actions; many steps become “must succeed before later HW access” gates. Wedging is a terminal policy state that blocks ioctls and changes recovery expectations. Driver-FLR is deliberately destructive and only used as a final teardown/reset path.
- Study notes: read in layers: userspace entry points (`xe_ioctls`, `xe_mmap`), device creation/probe ordering, then failure policy (`wedged`, FLR, remove/shutdown). The probe sequence shows subsystem dependencies more clearly than any individual header.
