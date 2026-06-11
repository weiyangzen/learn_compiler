# Research: sources/bpf-next/drivers/gpio/gpio-en7523.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-en7523.c`
Airoha EN7523 GPIO controller using `gpio_generic_chip` for data access plus custom direction/output-enable handling across two 16-pin direction registers. `airoha_dir_set()` programs a 2-bit-per-pin direction layout and a separate output-enable bitmap; probe maps four resources (`data`, two `dir`, `output`) and registers a 32-line chip. Study notes: the controller model is unusual because output direction and output enable are separate, and there is no IRQ support or DT-configured line count in the visible code.
