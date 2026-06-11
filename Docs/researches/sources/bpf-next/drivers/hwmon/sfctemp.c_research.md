# Research: sources/bpf-next/drivers/hwmon/sfctemp.c

Source group: `group-001896-f0098f779770`
Grouped report: `Docs/researches/groups/group-001896-f0098f779770_research.md`

## `sources/bpf-next/drivers/hwmon/sfctemp.c`
- Purpose: hwmon driver for StarFive JH71x0 on-chip temperature sensor hardware.
- Important symbols: control bits `SFCTEMP_RSTN/PD/RUN`, conversion constants `SFCTEMP_Y1000/Z/K1000`, and enable/disable sequences that coordinate clocks, resets, and analog power timing.
- Dependencies/config: MMIO, clocks, resets, hwmon, platform OF matching.
- Integration role: probe maps registers, acquires `sense`/`bus` clocks and resets, asserts resets, installs a devm cleanup action, enables the sensor immediately, then exposes `temp_input` and `temp_enable`.
- Risks/study notes: power-up/down ordering and microsecond delays are hardware-critical; reads fail with `-ENODATA` if the sensor is disabled; the conversion uses a fixed linear formula from raw `DOUT`.
