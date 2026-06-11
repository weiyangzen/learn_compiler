# Research: sources/bpf-next/drivers/pinctrl/nomadik/Makefile

Source group: `group-003013-eeaf4aa4ebee`
Grouped report: `Docs/researches/groups/group-003013-eeaf4aa4ebee_research.md`

## `sources/bpf-next/drivers/pinctrl/nomadik/Makefile`
- Purpose: object list wiring Kconfig symbols to built translation units for the Nomadik directory.
- Important symbols/config: `obj-$(CONFIG_PINCTRL_ABX500) += pinctrl-abx500.o`, plus separate objects for `pinctrl-ab8500.o`, `pinctrl-ab8505.o`, `pinctrl-nomadik.o`, `pinctrl-nomadik-stn8815.o`, `pinctrl-nomadik-db8500.o`.
- Dependencies/integration: `pinctrl-ab8500.o` and `pinctrl-ab8505.o` provide SoC data/init helpers consumed by `pinctrl-abx500.o`; the rest are separate Nomadik-family drivers not shown here.
- Risks: build composition is split, so enabling `PINCTRL_AB8500` or `PINCTRL_AB8505` without `PINCTRL_ABX500` is prevented only by Kconfig, not Makefile logic.
- Study notes: useful to confirm the ABx500 implementation is layered as one common driver plus per-chip data files.
