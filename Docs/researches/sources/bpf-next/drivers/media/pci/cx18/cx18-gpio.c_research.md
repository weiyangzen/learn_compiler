# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-gpio.c

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-gpio.c`
- Purpose: manages GPIO-backed board logic, split into a GPIO audio-mux logical subdevice and a GPIO reset-controller logical subdevice.
- Important functions: `gpio_write()` mirrors cached `gpio_dir`/`gpio_val` into low/high GPIO register banks; `gpio_reset_seq()` asserts/deasserts reset masks with timing delays; `cx18_gpio_init()` seeds GPIO state from the board table and enables XC2028 reset pins when needed.
- Subdevice ops: `gpiomux_*` routes tuner/line/radio audio by board-specific masks; `resetctrl_reset()` exposes reset operations for I2C slaves, Z8F0811 IR, and XC2028 tuners through `V4L2_SUBDEV_CORE_OPS.reset`.
- Dependencies/integration: consumes board GPIO tables, register IO helpers, and XC2028 reset semantics; `cx18_gpio_register()` registers one of the two logical subdevices with the main V4L2 device.
- Risks/study notes: reset logic assumes `active_lo_mask` and `active_hi_mask` are disjoint subsets of configured output bits; comments acknowledge some board GPIO maps are guesses, so runtime behavior may depend on undocumented hardware wiring.
