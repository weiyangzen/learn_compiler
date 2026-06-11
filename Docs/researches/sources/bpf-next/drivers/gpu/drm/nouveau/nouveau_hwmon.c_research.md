# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_hwmon.c

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_hwmon.c`
Registers and serves hwmon/sysfs telemetry and controls for temperature, fan, voltage, PWM, and power sensing. It builds a `hwmon_chip_info` with visibility/read/write callbacks and optional extra attribute groups for fan auto-point and PWM min/max controls.

Dependencies include Linux hwmon framework, ACPI guard, and NVKM thermal/voltage/iccsense subdevices. Integration role: optional auxiliary subsystem initialized from `nouveau_drm_device_init()` after display/TTM bring-up, exposing operational metrics through standard hwmon interfaces.

Risks/study notes: many reads return `-EINVAL` if runtime power is off, so userspace behavior depends on PM state. Capability checks are dynamic and rely on backend function pointers like `therm->attr_get/attr_set` and `fan_get`, which makes this file a thin adapter over NVKM subdevices rather than policy owner.
