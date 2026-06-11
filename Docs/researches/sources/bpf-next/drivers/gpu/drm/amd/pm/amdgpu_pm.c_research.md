# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/amdgpu_pm.c

Source group: `group-001581-cfb63d7282f0`
Grouped report: `Docs/researches/groups/group-001581-cfb63d7282f0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/amdgpu_pm.c`
This is the PM user-interface layer for AMDGPU: it exposes power-management state through sysfs, hwmon, debugfs, and the newer `gpu_od` kobject tree, while delegating real policy/sensor work to DPM/SMU backends.

Important symbols and flow:
- Access guards: `amdgpu_pm_dev_state_check()`, `amdgpu_pm_get_access()`, `amdgpu_pm_get_access_if_active()`, `amdgpu_pm_put_access()` centralize reset/suspend/runtime-PM safety.
- Sysfs handlers cover legacy power states (`power_dpm_state`), forced performance levels, per-clock DPM masks, PP tables/features, overdrive (`pp_od_clk_voltage`), power profile mode, thermal cap, SmartShift, metrics, board telemetry, and PM policies.
- Attribute metadata is driven by `amdgpu_device_attrs[]` plus per-attribute `attr_update` callbacks such as `default_attr_update()`, `pp_dpm_clk_default_attr_update()`, and `pp_od_clk_voltage_attr_update()`; these gate visibility and writability by ASIC/IP version, SR-IOV mode, APU/dGPU status, and backend support.
- Hwmon support is large and dynamic: `hwmon_attributes_visible()` hides unsupported fan, voltage, temperature, power-cap, and clock nodes based on runtime capability probes.
- Overdrive fan-control sysfs is modeled as a dynamic tree via `struct od_feature_set`, `struct od_kobj`, `struct od_attribute`, `amdgpu_od_set_init()`, and `amdgpu_od_set_fini()`.
- Debugfs support (`amdgpu_debugfs_pm_info_show()`, `amdgpu_pm_prv_buffer_read()`) provides snapshot diagnostics and PMFW private buffer access when enabled.

Dependencies and integration:
- Heavy reliance on `amdgpu_dpm_*` APIs for every backend action and capability probe.
- Uses DRM device plumbing, Linux runtime PM, hwmon/sysfs/debugfs/kobject APIs, PCIe helpers, and SR-IOV helpers.
- Acts as the boundary between generic kernel interfaces and ASIC-specific PM implementations.

Risks and sharp edges:
- Capability gating is highly fragmented; adding a new attribute requires keeping enum IDs, metadata tables, visibility callbacks, and backend support checks aligned.
- Many text parsers (`amdgpu_set_pp_od_clk_voltage()`, `amdgpu_set_pp_power_profile_mode()`, `amdgpu_read_mask()`, policy parsers) are hand-rolled and sensitive to format/length assumptions.
- Runtime-PM pairing must stay exact; several paths return early after backend failure.
- Some behavior is intentionally partial, e.g. `smartshift_bias` only updates a global variable and leaves a `TODO` for SMU messaging.
- The file mixes legacy interfaces, new OD hierarchy, hwmon, and debugfs, so regression scope is broad.

Study notes:
- Read this file as interface glue, not policy logic.
- Trace one representative path end-to-end: sysfs write -> access check -> `amdgpu_dpm_*` backend -> optional task dispatch.
- The `attr_update`/`is_visible` logic is the key to understanding why nodes appear or become read-only on certain ASICs/virtualization modes.
