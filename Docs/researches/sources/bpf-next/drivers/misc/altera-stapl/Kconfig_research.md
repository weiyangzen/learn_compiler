# Research: sources/bpf-next/drivers/misc/altera-stapl/Kconfig

Source group: `group-002300-7114e6023942`
Grouped report: `Docs/researches/groups/group-002300-7114e6023942_research.md`

## `sources/bpf-next/drivers/misc/altera-stapl/Kconfig`
Purpose: build-time switch for the Altera STAPL/JAM FPGA programming support.
Important symbols: `CONFIG_ALTERA_STAPL` is a tristate gated by `I2C`; a visible comment explains unavailability when `!I2C`.
Dependencies: Kconfig `I2C`.
Integration role: controls whether the `altera-stapl` composite object is built.
Risks: help text is minimal and does not explain runtime interfaces or hardware expectations.
Study notes: the dependency text says “requires I2C”, but the implementation also includes optional LPT/JTAG support.
