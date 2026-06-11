# Research: sources/bpf-next/drivers/misc/keba/Kconfig

Source group: `group-002305-c381ad6b654a`
Grouped report: `Docs/researches/groups/group-002305-c381ad6b654a_research.md`

## `sources/bpf-next/drivers/misc/keba/Kconfig`
- Purpose: Kconfig entrypoints for KEBA CP500 FPGA support and the LAN9252 configuration helper.
- Important symbols/configuration:
  - `CONFIG_KEBA_CP500`: PCI + I2C dependent, selects `AUXILIARY_BUS`.
  - `CONFIG_KEBA_LAN9252`: SPI dependent and gated on `KEBA_CP500 || COMPILE_TEST`.
- Dependencies/integration:
  - `KEBA_CP500` is the parent feature that discovers/registers FPGA subdevices.
  - `KEBA_LAN9252` is a separate SPI driver used by the CP500 stack.
- Risks:
  - `LAN9252` depends on the CP500 flow for practical deployment, but can be compile-tested separately.
- Study notes:
  - Module names are documented here: `cp500` and `lan9252`.
