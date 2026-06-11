# Research: sources/bpf-next/drivers/platform/x86/dell/alienware-wmi-legacy.c

Source group: `group-003082-64e21d017497`
Grouped report: `Docs/researches/groups/group-003082-64e21d017497_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/alienware-wmi-legacy.c`
- Purpose: legacy Alienware WMI backend implementing AlienFX LED updates via the older GUID/method layout.
- Important symbols:
  - `struct legacy_led_args` packages `colors`, `brightness`, and `state` into the firmware ABI.
  - `legacy_wmi_update_led()` either sends power-control state via `LEGACY_POWER_CONTROL_GUID` or performs the normal zone update through `alienware_wmi_command()`.
  - `legacy_wmi_probe()` builds `alienfx_platdata` with legacy update ops and delegates to `alienware_alienfx_setup()`.
- Dependencies/config: requires `CONFIG_ALIENWARE_WMI_LEGACY`, WMI core, and shared types from `alienware-wmi.h`.
- Integration role: binds WMI devices with `LEGACY_CONTROL_GUID`; it does not expose sysfs itself, only supplies backend ops to the common platform driver.
- Risks:
  - `legacy_wmi_update_brightness()` ignores its `brightness` argument and just reuses zone 0 update path; brightness behavior depends on firmware interpretation of `priv->global_brightness`.
  - The state-path split in `legacy_wmi_update_led()` is subtle: non-running control states bypass the common command wrapper entirely.
- Study notes: this backend is intentionally small; most user-visible behavior comes from the base file.
