# Research: sources/bpf-next/drivers/pinctrl/visconti/Makefile

Source group: `group-003069-859d64f5c301`
Grouped report: `Docs/researches/groups/group-003069-859d64f5c301_research.md`

## `sources/bpf-next/drivers/pinctrl/visconti/Makefile`
Purpose: Build rules for Visconti pinctrl objects.

Important symbols/configuration: `pinctrl-common.o` is built with `CONFIG_PINCTRL_VISCONTI`; `pinctrl-tmpv7700.o` is built with `CONFIG_PINCTRL_TMPV7700`.

Dependencies/integration: Mirrors the Kconfig layering: common core plus one SoC-specific frontend.

Risks/study notes: Straightforward. Any new Visconti SoC would need both a Kconfig symbol and a Makefile entry.
