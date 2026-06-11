# Research: sources/bpf-next/drivers/macintosh/Kconfig

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/macintosh/Kconfig`
- Purpose: Kconfig menu for Macintosh-specific hardware support, including ADB, PMU/CUDA/SMU, backlight, thermal control, rackmeter LEDs, and the Apple Motion Sensor.
- Important symbols/config: `MACINTOSH_DRIVERS` umbrella plus `ADB*`, `PMAC_*`, `WINDFARM_*`, `PMAC_RACKMETER`, `SENSORS_AMS*`.
- Dependencies/integration: heavily gated by architecture (`PPC`, `MAC`, `X86`) and by subsystem prerequisites like `INPUT`, `I2C`, `BACKLIGHT_CLASS_DEVICE`, `ATA`.
- Risks/study notes: many options select LED or trigger support indirectly; some legacy options are platform- and 32-bit-only.
