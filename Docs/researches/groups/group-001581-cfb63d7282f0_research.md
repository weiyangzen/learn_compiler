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

## `sources/bpf-next/drivers/gpu/drm/amd/pm/inc/amdgpu_dpm.h`
This is the main public PM/DPM interface header for the AMDGPU PM subsystem. It defines the core state structs used by the driver and declares the backend API that `amdgpu_pm.c` and other modules call.

Important symbols/configuration:
- Core runtime state: `struct amdgpu_ps`, `struct amdgpu_dpm`, `struct amdgpu_pm`, `struct amdgpu_dpm_thermal`, `struct amdgpu_dpm_dynamic_state`, `struct amdgpu_dpm_fan`.
- Capability/config enums: `gfx_change_state`, `amdgpu_int_thermal_type`, `amdgpu_runpm_mode`, `ip_power_state`.
- Overdrive feature bits: `OD_OPS_SUPPORT_*` flags back the `gpu_od` visibility logic in `amdgpu_pm.c`.
- Large prototype surface exposes sensor reads, clock/power tuning, PP table/profile control, fan control, PM metrics, reset paths, display clock coordination, policy management, temp metrics, and debugfs helpers.

Dependencies and integration:
- This is the contract between generic PM frontends and ASIC/SMU-specific implementations elsewhere in the tree.
- `struct amdgpu_pm` embeds Linux synchronization/list primitives and accumulates user-visible PM state such as `pm_attr_list`, `od_kobj_list`, `pp_force_state_enabled`, `stable_pstate_ctx`, and `od_feature_mask`.
- Backend functions generally use `-EOPNOTSUPP` to signal feature absence; the frontend relies on that heavily for visibility decisions.

Risks:
- The header is a broad coupling point: changing struct layout or semantics affects multiple PM backends and UI layers.
- Units are mixed across fields and APIs (MHz, 10 kHz, mV, millidegrees, watts/microwatts), so callers must convert carefully.
- Many structs carry raw pointers (`ps_priv`, tables, firmware/BO pointers), so lifetime ownership is external and implicit.

Study notes:
- Start with `struct amdgpu_pm` and `struct amdgpu_dpm`; they explain most state touched by `amdgpu_pm.c`.
- Then group prototypes by function family: sensors, overdrive, fan, power limits, metrics, reset/policy/display integration.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/inc/amdgpu_dpm_internal.h`
This is a very small internal-only header declaring `amdgpu_dpm_get_display_cfg(struct amdgpu_device *adev)`.

Purpose and integration:
- It separates one internal helper from the public PM header set.
- The name suggests it refreshes or retrieves display-related PM configuration for DPM logic, but only the prototype is visible here.

Risks and study notes:
- Minimal surface, but its existence signals a distinction between external PM APIs (`amdgpu_dpm.h`) and internal implementation helpers.
- No behavior is visible here, so useful follow-up is locating the implementation and call sites.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/inc/amdgpu_pm.h`
This header defines the generic PM sysfs attribute framework used by `amdgpu_pm.c`.

Important symbols/configuration:
- Attribute flags: `ATTR_FLAG_BASIC`, `ATTR_FLAG_ONEVF`, masks for type/mode selection.
- Attribute state enum: `ATTR_STATE_UNSUPPORTED` / `ATTR_STATE_SUPPORTED`.
- Stable attribute ID enum `amdgpu_device_attr_id`, used with `DEVICE_ATTR_IS(...)` pattern in `amdgpu_pm.c`.
- Metadata structs: `struct amdgpu_device_attr` and `struct amdgpu_device_attr_entry`.
- Helper macros: `AMDGPU_DEVICE_ATTR_RW`, `AMDGPU_DEVICE_ATTR_RO`, and the underlying `__AMDGPU_DEVICE_ATTR`.

Dependencies and integration:
- This is the schema for populating `amdgpu_device_attrs[]` in `amdgpu_pm.c`.
- It ties Linux `device_attribute` objects to AMDGPU-specific flags, IDs, and dynamic update callbacks.
- Also declares PM sysfs/debugfs lifecycle entry points.

Risks:
- The enum IDs and attribute table names must stay synchronized; `DEVICE_ATTR_IS()` comparisons depend on exact naming.
- The macros assume `amdgpu_get_<name>` / `amdgpu_set_<name>` symbol conventions, so renames are brittle.

Study notes:
- This file is best read alongside `amdgpu_pm.c`; on its own it defines the metadata model, not the behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/Makefile`
This make fragment wires legacy DPM sources into the broader AMD powerplay build.

Important configuration:
- Base path: `AMD_LEGACYDPM_PATH = ../pm/legacy-dpm`.
- Always-built manager object: `legacy_dpm.o`.
- Conditional objects:
  - `kv_dpm.o kv_smc.o` when `CONFIG_DRM_AMDGPU_CIK` is enabled.
  - `si_dpm.o si_smc.o` when `CONFIG_DRM_AMDGPU_SI` is enabled.
- Final integration appends expanded paths into `AMD_POWERPLAY_FILES`.

Integration role:
- It is the build-time switchboard for older Southern Islands / Sea Islands / Kaveri-era PM code.

Risks and study notes:
- Build composition depends entirely on Kconfig symbols; missing config means functionality is not compiled, not merely disabled at runtime.
- The naming shows “legacy-dpm” is still part of the unified `AMD_POWERPLAY_FILES` pipeline rather than a separate subsystem.

## `sources/bpf-next/drivers/gpu/drm/amd/pm/legacy-dpm/cik_dpm.h`
This is a narrow declaration header for one exported legacy PM IP block descriptor:

- `extern const struct amdgpu_ip_block_version kv_smu_ip_block;`

Purpose and integration:
- Lets other compilation units reference the Kaveri SMU IP block descriptor without defining it here.
- Despite the filename `cik_dpm.h`, the visible symbol is `kv_smu_ip_block`, which ties this header to legacy CIK/KV power-management plumbing.

Risks and study notes:
- Very thin header; the main risk is naming/context confusion because the file name and exported symbol are not obviously aligned.
- To understand its real role, the next step is finding where `kv_smu_ip_block` is defined and registered.
