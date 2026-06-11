# Research: sources/bpf-next/drivers/i2c/muxes/i2c-mux-gpio.c

Source group: `group-001917-917248caca0d`
Grouped report: `Docs/researches/groups/group-001917-917248caca0d_research.md`

## `sources/bpf-next/drivers/i2c/muxes/i2c-mux-gpio.c`
- Purpose: generic GPIO-controlled downstream mux driver.
- Important symbols: private `struct gpiomux`, GPIO setter `i2c_mux_gpio_set()`, select/deselect callbacks, firmware parser `i2c_mux_gpio_probe_fw()`.
- Configuration/data flow: parent bus comes from DT `i2c-parent` or ACPI parentage; channel values come from child `reg`/ACPI local address; `idle-state` and `settle-time-us` are optional; child adapters are added per configured mux value.
- Dependencies: GPIO descriptor arrays, OF/ACPI discovery, generic mux core, and root-adapter comparison to decide whether `mux_locked` is safe.
- Integration role: common simple mux implementation for boards where selection is just a binary GPIO value.
- Risks: `mux_locked` depends on all control GPIOs belonging to the same root I2C hierarchy; firmware-derived channel values must match actual GPIO encoding.
- Study notes: compare with `i2c-mux-gpmux.c`: this file owns GPIO bit patterns directly, while `gpmux` delegates state control to the mux subsystem.
