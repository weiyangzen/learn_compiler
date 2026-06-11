# Research: sources/bpf-next/drivers/phy/apple/Makefile

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/apple/Makefile`
- Purpose: build glue for the Apple PHY directory.
- Important configuration: `obj-$(CONFIG_PHY_APPLE_ATC) += phy-apple-atc.o` and `phy-apple-atc-y := atc.o`.
- Integration role: single-object module composition; no per-feature subobjects yet.
- Risks: none visible; build shape is intentionally minimal.
- Study notes: useful when mapping Kconfig symbol to resulting module name (`phy-apple-atc`).
