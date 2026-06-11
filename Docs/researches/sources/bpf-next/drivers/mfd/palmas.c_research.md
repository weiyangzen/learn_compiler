# Research: sources/bpf-next/drivers/mfd/palmas.c

Source group: `group-002293-768efe520d25`
Grouped report: `Docs/researches/groups/group-002293-768efe520d25_research.md`

## `sources/bpf-next/drivers/mfd/palmas.c`
- Purpose: core MFD driver for TI Palmas/TPS6591x PMIC families over I2C, handling multi-address regmaps, IRQ demux, pad mux setup, and child population.
- Important symbols/config: three `palmas_regmap_config[]` entries cover three client address spaces; `palmas_irqs[]` and `tps65917_irqs[]` plus matching `regmap_irq_chip`s describe family-specific interrupt layouts; `palmas_driver_data` selects features/IRQ chip by compatible.
- Dependencies: I2C, regmap, regmap-irq, OF, MFD core, Palmas header helpers like `palmas_update_bits()`.
- Integration role: `palmas_i2c_probe()` may synthesize platform data from DT, creates dummy I2C clients for additional slaves, initializes per-slave regmaps, sets interrupt polarity/clear-on-read, derives GPIO/PWM/LED mux state from PAD1/PAD2 registers, writes `POWER_CTRL`, and then either populates OF children or leaves non-DT users to other mechanisms.
- Risks: `palmas_power_off()` and global `palmas_dev` assume a single system power-controller instance; probe writes mux/power control registers early, so DT values directly affect pin function and shutdown behavior; error cleanup uses `regmap_del_irq_chip()` even on some no-IRQ paths, which relies on the core tolerating null/uninitialized state.
- Study notes: `palmas_ext_control_req_config()` is an exported helper that maps external requestor IDs into PMIC resource assignment bits and unmasks PREQ sources, so it is part of the cross-driver ABI for Palmas consumers.
