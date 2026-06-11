# Research: sources/bpf-next/drivers/soc/fsl/qe/gpio.c

Source group: `group-003287-407598e20dca`
Grouped report: `Docs/researches/groups/group-003287-407598e20dca_research.md`

## `sources/bpf-next/drivers/soc/fsl/qe/gpio.c`
- GPIO driver for QE parallel I/O banks, plus a small exported pin-mux helper layer (`qe_pin_*`) that lets other drivers temporarily claim a GPIO-backed QE pin and switch it between GPIO mode and firmware-configured dedicated mode.
- Important symbols are `struct qe_gpio_chip`, shadow register `cpdata`, saved hardware config in `saved_regs`, GPIO ops (`qe_gpio_get`, `qe_gpio_set`, `qe_gpio_set_multiple`, direction setters), and the exported pin API (`qe_pin_request`, `qe_pin_free`, `qe_pin_set_dedicated`, `qe_pin_set_gpio`).
- Depends on the generic GPIO framework, OF platform mapping, QE PIO register definitions in `soc/fsl/qe/qe.h`, and `__par_io_config_pin()` from `qe_io.c`. Integration role is both a gpiochip provider and a lightweight QE pinctrl surrogate.
- Risks/study notes: `qe_pin_request()` explicitly relies on gpiochip internals and `gc->base` arithmetic instead of a formal pinctrl API. State restore only preserves a subset of bank registers captured at probe time, so it assumes firmware-initialized dedicated-function settings are the desired restore target.
