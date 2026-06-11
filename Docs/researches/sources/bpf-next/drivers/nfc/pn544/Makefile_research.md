# Research: sources/bpf-next/drivers/nfc/pn544/Makefile

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/pn544/Makefile`
- Purpose: object layout for the PN544 HCI core and its transports.
- Important symbols/config: `pn544_i2c-objs`, `pn544_mei-objs`, and `obj-$(CONFIG_...)` rules.
- Dependencies: Kconfig selections.
- Integration role: composes the shared `pn544.o` core plus I2C/MEI wrappers.
- Risks: none beyond build wiring.
- Study notes: the shared core is transport-agnostic; firmware download is only contributed by `i2c.o`.
