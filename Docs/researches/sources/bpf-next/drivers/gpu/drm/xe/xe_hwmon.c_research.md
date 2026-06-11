# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_hwmon.c

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hwmon.c`
- Purpose: implements the Xe hwmon frontend for discrete GPUs, exposing temperatures, power limits, energy, voltage, current limits, and fan RPM through the Linux hwmon/sysfs API.
- Key symbols: `struct xe_hwmon` caches scale shifts, boot power limits, energy/fan history, and thermal metadata; `xe_hwmon_get_reg()` is the central platform/channel register mapper; `xe_hwmon_*_is_visible/read/write()` form the hwmon ops surface; `xe_hwmon_get_preregistration_info()` preloads units, boot limits, energy baselines, fan baselines, and thermal mailbox state.
- Dependencies/configuration: heavy use of `xe_mmio`, `xe_pcode`, PM runtime guards, platform IDs (`XE_BATTLEMAGE`, `XE_DG2`, `XE_PVC`), mailbox capability flags such as `has_mbx_power_limits`, and Intel PMT telemetry for Battlemage energy reads.
- Integration role: registered by `xe_hwmon_register()` only on dGFX PF/non-VF devices; combines mailbox-backed and MMIO-backed implementations behind one hwmon device, and also installs custom sysfs attributes for power interval knobs.
- Risks/study notes: code is highly platform- and capability-conditional; power writes intentionally clamp both to hardware encoding limits and boot firmware defaults; energy handling relies on software accumulation to survive 32-bit counter wrap; `is_vram_ch_available()` mutates label state during visibility checks; visibility often depends on live register values, so sysfs surface can vary by firmware state.
