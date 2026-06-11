# Research: sources/bpf-next/drivers/platform/x86/msi-wmi-platform.c

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/msi-wmi-platform.c`
- Purpose: MSI WMI platform driver exposing raw WMI method access in debugfs and fan telemetry in HWMON.
- Important symbols: `MSI_PLATFORM_GUID`, `enum msi_wmi_platform_method`, `msi_wmi_platform_query()`, debugfs helper structs, `msi_wmi_platform_ec_init()`, `msi_wmi_platform_hwmon_init()`.
- Dependencies/integration: WMI transport plus mutex serialization, HWMON read-only fan channels, debugfs files for all WMI methods, DMI whitelist, and ACPI buffer parsing.
- Behavior details: Every WMI call uses a fixed 32-byte in/out buffer guarded by `wmi_lock`. Probe first validates WMI interface version, then EC flags/version, optionally creates per-method debugfs files, and registers four read-only fan inputs derived from raw tachometer periods.
- Risks: `force` is `module_param_unsafe` because it bypasses interface-version and platform checks. Debugfs exposes very low-level firmware calls directly; users can issue arbitrary 32-byte method payloads. The code assumes buffer[0] is a success flag for every method response.
- Study notes: This driver is closer to a firmware inspection/control surface than a polished feature driver.
