# Research: sources/bpf-next/drivers/platform/x86/dell/alienware-wmi-base.c

Source group: `group-003082-64e21d017497`
Grouped report: `Docs/researches/groups/group-003082-64e21d017497_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/alienware-wmi-base.c`
- Purpose: common Alienware front-end for LED/zone control, DMI quirks, and platform-device setup shared by legacy and WMAX WMI backends.
- Important symbols:
  - Global `alienfx` quirk pointer selects zone count and optional HDMI/amplifier/deepsleep groups.
  - `alienware_wmi_command()` wraps `wmidev_evaluate_method()`, returning integer outputs when present.
  - RGB sysfs surface: `lighting_control_state` plus `zone00`..`zone03` under `rgb_zones`.
  - `alienfx_probe()` registers a global LED class device `alienware::global_brightness`.
- Dependencies/config: DMI for quirks, WMI helper methods from backend-specific files, LED subsystem, platform device infrastructure, and `WMAX_DEV_GROUPS` from the header.
- Integration role:
  - Module init selects interface (`LEGACY` vs `WMAX`) based on `wmi_has_guid(WMAX_CONTROL_GUID)`.
  - Backend probes call `alienware_alienfx_setup()` to create a platform device carrying `alienfx_platdata`.
  - Sysfs visibility for zone attributes is driven by `alienfx->num_zones`.
- Risks:
  - `parse_rgb()` repacks hex input through a union with a plain `int`; byte ordering and nibble masking are layout-dependent and worth validating.
  - `zone_show()` uses `sprintf()` rather than `sysfs_emit()`.
  - Global `alienfx` and `alienware_interface` make behavior machine-wide rather than per-device.
- Study notes: this file is the policy/UI layer; transport-specific WMI packets live in the legacy/WMAX files.
