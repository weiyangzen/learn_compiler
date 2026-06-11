# Research: sources/bpf-next/drivers/platform/x86/bitland-mifs-wmi.c

Source group: `group-003081-1408909074bb`
Grouped report: `Docs/researches/groups/group-003081-1408909074bb_research.md`

## `sources/bpf-next/drivers/platform/x86/bitland-mifs-wmi.c`
- Purpose: WMI driver for Bitland notebooks, exposing platform profile, hwmon fan/temp data, keyboard backlight, GPU mode, keyboard RGB mode, fan boost, and a hotkey event path.
- Important symbols/config:
  - Two GUIDs split control vs event devices; `enum bitland_wmi_device_type` selects probe behavior.
  - `struct bitland_mifs_input/output/event` defines the vendor WMI wire format.
  - `bitland_mifs_wmi_call()` serializes all firmware calls behind `data->lock`.
  - Platform profiles map vendor modes (`balanced/performance/quiet/full speed`) onto standard `platform_profile` options.
- Dependencies/integration:
  - Uses WMI bus, platform profile, hwmon, LED class, sparse-keymap input, PM, and a global blocking notifier chain for cross-instance coordination.
  - Control device registers `platform_profile`, `hwmon`, LED, and sysfs attributes; event device registers only input handling.
- Integration role:
  - Splits firmware control and firmware event ingestion across two WMI devices while keeping user-visible state synchronized through notifier callbacks.
- Risks:
  - Global notifier chain is process-wide, so multi-device behavior depends on careful event routing.
  - Performance profiles are power-source constrained by `bitland_check_performance_capability()`, which assumes AC type and `power_supply_is_system_supplied()` are sufficient gating.
  - The visible `hwmon_ops` initializer uses `.visible = 0444`; in current hwmon APIs this is atypical and may indicate a compile/API mismatch in the shown code.
  - Sysfs string parsing via `sysfs_match_string()` depends on exact input formatting.
- Study notes:
  - Read control-plane WMI structs first, then probe split by GUID, then notify handling.
  - The interesting design choice is the dual-device WMI model with a notifier chain used to fan out event-driven updates to LED/platform-profile/hwmon consumers.
