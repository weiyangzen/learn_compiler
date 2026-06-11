# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-tpo-td043mtea1.c

Source group: `group-003491-eb06cc447248`
Grouped report: `Docs/researches/groups/group-003491-eb06cc447248_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-tpo-td043mtea1.c`
Purpose: SPI + regulator + GPIO controlled panel driver for the TPO TD043MTEA1 on a DPI path, with sysfs-tunable mode, gamma, and mirroring.

Important symbols/configuration: `struct panel_drv_data` tracks DSS linkage, power resources (`vcc_reg`, `reset_gpio`), gamma table, panel mode, mirror flags, and suspend/resume coordination bits. `tpo_td043_timings` defines the 800x480 mode. Register bit macros `TPO_R02_*`, `TPO_R03_*`, `TPO_R04_*` describe controller fields. `tpo_td043_write()` emits 16-bit SPI register writes. `tpo_td043_write_gamma()` packs 10-bit gamma entries across registers. Sysfs attributes `vmirror`, `mode`, and `gamma` directly program controller state.

Dependencies: SPI, regulator, GPIO, sysfs, PM sleep callbacks, and OMAP DSS DPI ops. Uses OF graph source lookup and DSS display registration.

Integration role: Provides the panel-specific control plane around a DSS DPI video stream. It additionally integrates with system suspend: if SPI is suspended while the display is active, panel programming is deferred/restored through the SPI device PM callbacks rather than the normal DSS enable path.

Risks: Sysfs stores write live hardware state without explicit locking in the shown code. `mode_store` and `gamma_store` accept user input and immediately program SPI, so malformed but syntactically valid values can create panel-specific undefined behavior. Suspend handling is subtle: `tpo_td043_enable()` skips `power_on()` when `spi_suspended` is set and relies on PM resume to finish hardware programming.

Study notes: Track three control layers separately: DSS enable/disable, panel power sequencing, and SPI PM suspend/resume. The sysfs surface is unusually direct compared with the other panel drivers here.
