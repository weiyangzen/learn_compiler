# Research: sources/bpf-next/drivers/hwmon/macsmc-hwmon.c

Source group: `group-001889-ad9c1a6787cd`
Grouped report: `Docs/researches/groups/group-001889-ad9c1a6787cd_research.md`

## `sources/bpf-next/drivers/hwmon/macsmc-hwmon.c`
- Purpose: dynamic hwmon driver for Apple Silicon SMC sensors, driven entirely by device-tree-described key lists and supporting temperatures, voltages, currents, power, and fans.
- Important symbols: `struct macsmc_hwmon_sensor`, `struct macsmc_hwmon_fan`, and aggregate `struct macsmc_hwmon`. Key parsing uses `apple_smc_get_key_info()` and runtime type dispatch. `macsmc_hwmon_read_key()` supports SMC types `'flt '` and `'ioft'`; fan writes support `'flt '` and `'ui8 '`.
- Configuration/dependencies: depends on Apple SMC MFD APIs and a child DT node enumerating sensor keys with properties like `apple,key-id`, `label`, `apple,fan-minimum`, `apple,fan-maximum`, `apple,fan-target`, and `apple,fan-mode`. Optional module parameter `fan_control` enables writable fan targets.
- Integration role: creates `hwmon_channel_info` arrays at runtime based on which DT-described keys successfully probe, making this driver highly platform-specific and data-driven.
- Risks: type support is intentionally narrow; unsupported SMC key types simply fail sensor creation. Fan control bypasses SMC policy when `fan_control=1`; write safety depends on min/max keys being present and accurate. The float conversion code handles overflow/saturation manually and is subtle.
- Study notes: the most important pattern is the two-phase build: parse SMC metadata per DT child, then synthesize `hwmon_channel_info` config arrays dynamically.
