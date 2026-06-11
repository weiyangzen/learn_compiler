# Research: sources/bpf-next/drivers/iio/gyro/bmg160_core.c

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/bmg160_core.c`
Purpose: regmap-based core for Bosch BMG160/BMI055/BMI088 gyroscope devices with buffered sampling, motion events, triggers, runtime PM, and mount matrix support.
Important symbols: large register map and tables for sample frequency/filter/range; `bmg160_chip_init()` resets, validates chip ID, sets defaults, and initializes interrupt mode; `read_raw`/`write_raw` expose temp, angular velocity, scale, ODR, and LPF; event path uses any-motion threshold/config APIs; trigger path supports both data-ready and motion triggers.
Dependencies/integration: requires regmap transport, regulators `vdd`/`vddio`, optional IRQs, IIO trigger/buffer/event frameworks, runtime/system PM, and exported symbols for wrapper drivers.
Risks/study notes: some table lookups (`bmg160_set_filter`, `bmg160_get_filter`) assume a matching entry without explicit bounds check after search; power-state transitions are interleaved with mutex locking and autosuspend, so sequencing bugs would affect both raw reads and interrupt enablement.
