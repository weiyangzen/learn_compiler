# Research: sources/bpf-next/drivers/macintosh/windfarm_smu_sensors.c

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm_smu_sensors.c`
- Purpose: exposes base SMU ADC sensors and synthesizes a `"cpu-power"` sensor from voltage/current readings and calibration partitions.
- Key symbols: calibration globals `cpuvcp`, `cpudiode`, `slotspow`, `debugswitches`; sensor constructors `smu_ads_create()` and `smu_cpu_power_create()`; conversion paths `smu_cputemp_get()`, `smu_cpuamp_get()`, `smu_cpuvolt_get()`, `smu_slotspow_get()`.
- Dependencies/integration: SMU simple command queue, OF sensor nodes, SDB partitions, and Windfarm sensor registration. `smu_cpu_power` optionally uses a quadratic transform on selected machine families.
- Risks: calibration pointers come straight from SDB partition memory and are assumed valid for module lifetime. Fake-voltage mode is selected by a debug-switch bit, materially changing power output. Only one combined CPU power sensor name (`"cpu-power"`) is created here, unlike SAT-based multi-core naming.
