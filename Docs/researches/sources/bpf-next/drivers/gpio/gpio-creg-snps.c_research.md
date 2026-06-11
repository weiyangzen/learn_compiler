# Research: sources/bpf-next/drivers/gpio/gpio-creg-snps.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-creg-snps.c`
Synopsys CREG GPIO driver for controllers where multiple GPIO outputs are packed into a single shared 32-bit control register with per-line bit widths/shifts. `creg_layout` encodes the hardware ABI (`shift`, `on`, `off`, `bit_per_gpio`), `creg_gpio_set()` does locked read-modify-write packing, and probe validates the chosen layout against `ngpios` before registering an output-only chip. Integration is via DT compatibles mapping to static layouts (`snps,creg-gpio-axs10x`, `snps,creg-gpio-hsdk`); risks are rigid layout dependence and lack of input/direction-in semantics.
