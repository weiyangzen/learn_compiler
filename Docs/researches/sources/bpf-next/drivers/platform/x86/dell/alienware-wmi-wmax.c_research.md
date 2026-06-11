# Research: sources/bpf-next/drivers/platform/x86/dell/alienware-wmi-wmax.c

Source group: `group-003082-64e21d017497`
Grouped report: `Docs/researches/groups/group-003082-64e21d017497_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/alienware-wmi-wmax.c`
- Purpose: newer Alienware WMAX backend, covering both AlienFX controls and AWCC thermal/hwmon/platform-profile/debugfs features.
- Important symbols:
  - WMAX method IDs (`WMAX_METHOD_*`) for HDMI, deepsleep, brightness, and zone control.
  - AWCC method IDs (`AWCC_METHOD_*`) and operation enums for resource discovery, temperatures, RPM, fan boost, thermal profiles, GPIO, and G-Mode.
  - `struct awcc_priv` caches system description counts, discovered fan/temp IDs, supported platform profiles, debugfs state, and optional hwmon/platform_profile devices.
  - Module params `force_hwmon`, `force_platform_profile`, `force_gmode` override DMI-detected quirks.
- Dependencies/config: WMI, DMI, hwmon, debugfs, platform_profile, PM suspend/resume, bitmap helpers, and shared Alienware front-end infrastructure.
- Integration role:
  - `alienware_wmax_wmi_init()` DMI-matches `awcc_dmi_table`, mutates `awcc` quirks based on module params, and registers the WMI driver.
  - Probe either sets up AWCC (`alienware_awcc_setup()`) or plain AlienFX (`alienware_alienfx_setup()`).
  - Exposes extra sysfs groups (`hdmi`, `amplifier`, `deepsleep`), hwmon sensors plus writable `fanN_boost`, platform profile, and debugfs dumps/GPIO controls.
- Risks:
  - Force parameters mutate the shared quirk struct directly, including static DMI quirk instances; that is global state, not per-device.
  - `deepsleep_store()` logs failure on `if (!ret)` instead of `if (ret < 0)`, suggesting inverted error reporting.
  - `source_show()`, `cable_show()`, `status_show()`, `deepsleep_show()` print “unknown ... status” using `ret` in some branches rather than `out_data`.
  - `bitmap_copy(&fan_data->auto_channels_temp, gather, BITS_PER_LONG)` stores only one machine word, so this mapping assumes temp-channel bitmap fits in `unsigned long`.
  - AWCC resource parsing heavily trusts firmware ordering/count semantics.
- Study notes: this is the densest file in the subset; the main mental model is “WMAX LED controls + optional AWCC telemetry/control stack”.
