# Research: sources/bpf-next/drivers/pinctrl/uniphier/Makefile

Source group: `group-003067-d6104c02186e`
Grouped report: `Docs/researches/groups/group-003067-d6104c02186e_research.md`

## `sources/bpf-next/drivers/pinctrl/uniphier/Makefile`
- Purpose: Kbuild manifest for UniPhier pinctrl sources.
- Important symbols/configuration: unconditional core build `obj-y += pinctrl-uniphier-core.o`; conditional per-SoC objects keyed by each `CONFIG_PINCTRL_UNIPHIER_*` symbol.
- Dependencies: Assumes the shared core is always needed when the directory is built, while SoC table files are optional.
- Integration role: Encodes the split architecture of UniPhier pinctrl support: one common core plus many SoC-specific frontends.
- Risks: The unconditional `obj-y` core means directory inclusion must already be correctly gated elsewhere; otherwise unused core code still builds. Symbol/file drift between this Makefile and Kconfig is the main maintenance hazard.
- Study notes: The one-to-one mapping between Kconfig entries and SoC object files makes the layering explicit and easy to trace.
