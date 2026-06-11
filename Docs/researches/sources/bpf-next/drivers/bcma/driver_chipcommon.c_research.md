# Research: sources/bpf-next/drivers/bcma/driver_chipcommon.c

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/bcma/driver_chipcommon.c`
- Purpose: driver for the BCMA ChipCommon core, covering PMU hookup, flash detection, watchdog setup, GPIO register access, and serial-port discovery.
- Important symbols/config: `bcma_core_chipcommon_early_init()/init()`, `bcma_chipco_watchdog_*`, `bcma_core_chipcommon_flash_detect()`, GPIO helpers (`*_gpio_*`), `bcma_chipco_serial_init()`.
- Dependencies: BCMA PMU/chipcommon register helpers, platform device registration for watchdog/flash child devices, optional MIPS support.
- Integration role: central SoC-management block for BCMA buses; initializes clocks/resources early, detects boot flash attachment, exposes watchdog and GPIO capabilities, and configures UART metadata.
- Risks/study notes: heavy chip/revision-specific branching and hardcoded magic values; flash detection only runs for `BCMA_HOSTTYPE_SOC`; unsupported power-control capability is logged but not implemented; watchdog behavior diverges between PMU-backed and legacy ChipCommon timers.
